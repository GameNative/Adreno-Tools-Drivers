# 50 — The map-count ceiling

This file opened as *"the ceiling is real but it is not this crash"*. Stage 0 falsified that: a full
session of H dies **at the ceiling**, with a failed `mmap` as the first thing to go wrong. What
follows is the corrected version — the mechanism, the measurement on both drivers, and the part that
still stands.

## What the ceiling is

Three resources get conflated when a Linux process dies allocating memory:

| resource | observed | capped? |
|---|---|---|
| RSS | 9.2 GB peak in H | no |
| `VmSize` (address space) | 225 GB | no |
| **mapping count** | 65 771 at death in H | **yes — `vm.max_map_count = 65 530`** |

Every distinct `mmap()` creates one VMA, and the kernel caps the *count* independently of size. A
4 KB BO and a 64 MB BO cost exactly the same one mapping. Worse, `munmap` of a hole inside an
existing mapping **splits** one VMA into two, so free/allocate churn increases the count: the number
is monotonic under churn, not merely under growth.

Windows has no VMA count, and desktop Linux has the same 65 530 but no vkd3d / zink / FEX layer
multiplying mappings underneath the guest. That is why a Windows title which is fine everywhere
else can die here.

## The two drivers, measured on the same title

```
                  start maps   peak maps   slope      death
rutabaga           21 750       30 838     11.4 /s    none, still running at 698 s
H (ours)           28 182       65 771     26.8 /s    at 1 401 s, scudo internal map failure
```

Rutabaga at 11.4 maps/s would need another ~50 minutes to reach the ceiling. Ours arrives in 23
minutes and dies there. **The difference in slope is the whole story**, and it is not a difference in
what either driver does with BOs — it is that ours keeps 1 208 MiB of pipeline state in 9 663 separate
128 KB chunks while its guest heap also grows without bound.

## Where the count comes from — measured, not estimated

Two earlier estimates in this file were wrong and are corrected here.

**Guest heap is not negligible.** The old figure was ~904 mappings (1.4 %) on the assumption that wine
allocates in 15.81 MB subheaps. It does not: `HEAP_MAX_GROW_SIZE` caps a single grow call, and large
guest allocations each get their own mapping. Measured at 55 000 maps: **22 057 unnamed `anon rw-p`**
entries, median 112 KB, plus 12 358 `anon ---p` guard entries that pair with them. Sizes are arbitrary
page multiples, which is what one mmap per allocation looks like — 36 864 ×944, 40 960 ×756,
61 440 ×613, 45 056 ×483, 102 400 ×461 at a mid-session sample.

**The driver is the majority, and the only part that never tapers.** A 60 s steady-state window:

```
 +664   /kgsl-3d0 (deleted)    58 %     0 freed, 0 ever freed in the whole session
 +200   (anon ---p)            17 %
 +178   (anon rw-p)            15 %
 +107   [anon] rw-p             9 %
```

43 % of the total growth over the session, 71 % in the last three minutes: the guest bursts taper and
the driver does not.

**86 % of the driver's mappings are one allocator.** 9 663 of 11 174 kgsl mappings are exactly
131 072 B — the `pipeline_suballoc` default chunk from `tu_device.cc:3118`. 1 208 MiB, and not one
freed. `kgsl_profiling_suballoc` shares the 128 KB default but only serves performance queries;
`event_suballoc` and `vis_stream_suballocator` are `getpagesize()` and match the 302 × 4 096 entries.

## The complete list of VMA-creating paths in turnip

Kept because it is the correct answer to "why can a long session exhaust the count", and because it
bounds what a driver-side fix can buy.

| # | site | unit of cost | file |
|---|---|---|---|
| 1 | `kgsl_bo_init()` → `IOCTL_KGSL_GPUMEM_ALLOC_ID` or `IOCTL_KGSL_GPUOBJ_ALLOC`, then `mmap(MAP_SHARED)` | **1 per BO** | `tu_knl_kgsl.cc` |
| 2 | `tu_bo_init_new()` / `tu_bo_init_new_explicit_iova()` | wrapper over 1 | `tu_bo.cc` |
| 3 | `tu_suballoc_bo_alloc()` | 1 **only when the chunk is full or the single recycled slot is taken** | `tu_suballoc.cc` |
| 4 | `kgsl_sparse_vma_init()` / `tu_sparse_vma_init()` | 1 VA range per sparse resource | `tu_knl_kgsl.cc` |
| 5 | descriptor pool BO (`tu_CreateDescriptorPool`) | 1 per pool | `tu_descriptor_set.cc` |
| 6 | command buffer / pool BOs | 1 per `VkCommandPool` BO | `tu_cmd_buffer.cc` |
| 7 | the device suballocators (trace, profiling, event, vis-stream, autotune) | 1 per chunk when it fills | `tu_device.cc`, `tu_autotune.cc` |
| 8 | shader variant BOs — `pvtmem` and `tess` | 1 each, **bypassing the suballocator** | `tu_shader.cc`, `tu_pipeline.cc` |

There is no `mmap` of per-PSO state outside these: a pipeline's state and its compiled shader are
carved out of `pipeline_suballoc` chunks.

Deliberately not in the list: `mmap` inside `tu_knl_drm_*` (the DRM backend is unused here — the
container runs the KGSL path), and `munmap` paths (this tree already returns memory correctly via
`unmap_area()`; a freed mapping that leaves a hole does not reduce the count anyway).

## What this bounds, revised

A driver-side reduction can come from **fewer BOs** or **fewer VA ranges** — never from allocating
smaller ones. Stage 0 makes that concrete instead of theoretical:

- **Chunk size scales the count linearly for a fixed byte total.** 1 208 MiB in 128 KB chunks is
  9 663 VMAs; at 1 MB it is 1 208. This is the largest single lever available and it is inside the
  driver.
- **Nothing is ever freed.** `tu_suballoc_bo_free` (`tu_suballoc.cc:116`) caches a chunk only when
  `refcnt == 1` and the single `cached_bo` slot is empty; during precache every chunk is still
  referenced by a live PSO, so the cache never engages. A per-size-class free list is the fix, not a
  bigger `cached_bo`.
- **The recycle slot is simply never reached.** `tu_suballoc_bo_free` caches a chunk only when
  `refcnt == 1` and `cached_bo` is empty; during precache every chunk is still referenced by a live
  PSO, so the single slot never engages and every new chunk is a new mapping. The reuse path itself
  is correct — `next_offset = size` at `:102` runs for recycled chunks too, below the
  `if (!suballoc->bo)` block — so the fix is a per-size-class free list, not a bigger slot.
- **The guest heap is the rest**, and wine hands each large allocation its own mapping, so
  `HEAP_MAX_GROW_SIZE` moves the subheap count and not the per-allocation mappings.

The sysctl work (PR #2525) remains legitimate independently: it raises the ceiling for *any* of these
paths, and H's measured death proves the ceiling is reachable, not theoretical.
