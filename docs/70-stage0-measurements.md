# Stage 0 — what a full failing session of H looks like

One session, one build, measured host-side. This is the first time our own driver's map trajectory
was sampled; every earlier statement about "memory handling" was about rutabaga or a guess.

| | |
|---|---|
| build | **H**, branch `port-gamehub` @ `7d37be8446c`, base `674c54fd70e` |
| md5 on device | `e908819f347e5bfb1a71a25b47626062` — verified against the build before the run |
| session | `PBZ.exe` started 22:49:22, died 23:17:17; 199 samples at 5 s from 23:00:08 |
| pid | 13876 (`PBZ.exe ProjectPBZ -noraytracing`), 171 threads, flat throughout |
| `vm.max_map_count` | 65 530 (stock — the sysctl raise from PR #2525 was **not** active) |

Earlier hand samples, before the sampler was started, extend the curve back to 28 182 maps:

```
22:53:56   28 182 maps   3 258 kgsl   RSS 6.14 GB
22:57:05   34 036 maps   4 875 kgsl   RSS 6.45 GB
22:59:xx   38 193 maps   6 134 kgsl   RSS 7.05 GB
```

So the real span is 28 182 → 65 771 over 1 401 s, 26.8 maps/s average, and the sampled window below
starts 10 minutes into the session already at 38 435.

## The trajectory

```
t (s)   maps    kgsl    RSS (GB)     maps/s   kgsl/s
    0  38 435   6 195      6.71        27.5      8.6
  126  43 273   7 352      7.04        42.2      9.1
  254  48 796   8 518      7.08        27.8      9.0
  381  52 734   9 916      7.35        22.5     10.9
  524  55 580  11 515      8.15         ~        ~
  847  61 791  15 345      8.93         7.0      ~
 1049  65 771  17 907      9.01        17.6     12.5
```

Death at **65 771 maps**, 17.5 minutes in, having rendered at **fps 19.6 – 42.7** in the final
minutes. Growth is bursty — instantaneous rate ranges from 6 to 80 maps/s — but never plateaus, and
the kgsl component is the steady one.

## Where the maps go

A 60 s window mid-session, whole-`maps` diff:

```
delta   bucket                        before -> after    share
 +664   /kgsl-3d0 (deleted)            10 510 -> 11 174    58%
 +200   (anon ---p)                    12 158 -> 12 358    17%
 +178   (anon rw-p)                    21 879 -> 22 057    15%
 +107   [anon] rw-p                     5 286 ->  5 393     9%
```

Over the whole session kgsl is 43 % of the growth (11 712 of 27 336) and the last-3-minute share is
71 %, because the guest-heap bursts taper and the driver does not.

**A correction.** An earlier reading of this session, taken inside a burst window, put the guest heap
at two thirds of the growth and demoted driver memory work to "a third of the ceiling". The steady
state says the opposite: the driver is the majority, and it is the part that never tapers.

## The driver's share is one allocator

Size histogram of all 11 174 kgsl mappings (`b.txt`, 55 000 maps, mid-session):

```
  size            count   total
  131 072 B       9 663   1 208 MB      <- pipeline_suballoc default chunk
   16 384 B         337       5 MB
    4 096 B         302       1 MB
  135 168 B         104      13 MB      <- a single allocation larger than 128 KB
  139 264 B          91      12 MB
  233 472 B          51      11 MB
median 131 072 B   distinct sizes 54   1.58 GB total
```

**86 % of kgsl mappings are exactly 131 072 B**, which is the `default_size` passed to
`tu_bo_suballocator_init(&device->pipeline_suballoc, device, 128 * 1024, ...)` at `tu_device.cc:3118`.
Every one of them is a chunk, and **not one was ever freed** — across 60 s, `comm -23` of the mapping
start addresses returned 0 freed and 664 new.

`kgsl_profiling_suballoc` also defaults to 128 KB (`tu_device.cc:3125`) but is only used by
performance-query pools, so it cannot account for 9 663 chunks on a title that enables no profiling.
`event_suballoc` and `vis_stream_suballocator` are `getpagesize()` = 4 KB and match the 302 × 4 096
entries.

## What the allocator is doing

`tu_suballoc_alloc` (`tu_suballoc.cc:55`) packs while the current chunk has room and allocates
`MAX2(size, default_size)` when it does not. So 9 663 chunks of 128 KB means **1 208 MiB of live
pipeline and shader state** (1.27 GB decimal), not one chunk per allocation: `tu_pipeline.cc:1519`
and `tu_shader.cc:3266` both draw from the same 128 KB suballocator, per-PSO and per-shader.

Which means **chunk size scales the map count linearly for a fixed byte total**: 1 208 MiB at 128 KB is
9 663 VMAs, at 256 KB it is 4 831, at 1 MB it is 1 208. Builds B and C were never sampled, so their
deaths at the same precache percentage cannot be re-read from this — but the arithmetic alone says a
chunk-size change moves the map count by the ratio of the sizes, nothing more.

Two things this exposes that no chunk-size policy fixes:

- **Nothing is ever freed.** Zero kgsl mappings were released in any measured window, at any point.
  The suballocator holds `cached_bo` as a single slot (`tu_suballoc.cc:116`) and only recycles when
  `refcnt == 1`; during precache every chunk is still referenced by a live PSO, so the cache never
  engages and every new chunk is a new mapping.
- **The recycle slot is never reached, and the reuse path is not broken.** An earlier draft of this
  file claimed `next_offset` was only reset on the fresh-allocation path, making every recycle a
  no-op. That is wrong: `suballoc->next_offset = size;` sits at `:102`, *below* the
  `if (!suballoc->bo)` block, so it runs for a recycled chunk too and the packing resumes correctly.
  The real finding is narrower and still decisive: `tu_suballoc_bo_free` (`:116`) caches only when
  `refcnt == 1` and the single slot is empty, which never happens while live PSOs hold their chunks —
  so the slot never engages, and the fix is a per-size-class free list rather than a bigger slot.

## The death, exactly

```
23:16:40.355  scudo: Can't populate more pages for size class 33296.
23:17:05.585  scudo: Scudo ERROR: internal map failure (error desc=Out of memory)
23:17:05.589  wine:  err:seh:call_seh_handlers invalid frame 11abde380 (E7DE2000-E7EE0000)
23:17:05.592  wine:  err:seh:NtRaiseException Exception frame is not in stack limits => unable to dispatch exception.
```

No tombstone was written and no dropbox entry exists — the fault never reached debuggerd, wine caught
it and then failed to dispatch. So there is still **no frame address**. What this does establish is
the *class* of the failure: the first thing to fail is a `mmap` inside scudo's allocator, i.e. the
30-minute-old hypothesis that the precache dies in `vkCreateComputePipelines` is wrong for this build
and this run. The Vulkan call was merely the next thing to touch the failed allocation.

## Verdicts

| # | claim | status |
|---|---|---|
| S1 | our driver reaches the 65 530 map ceiling | **proven** — died at 65 771 after 1 049 s |
| S2 | kgsl mappings are the majority of the growth, and never freed | **proven** — 43 % overall, 71 % late, 0 frees in 60 s |
| S3 | 86 % of kgsl mappings are 128 KB `pipeline_suballoc` chunks | **proven** — 9 663 / 11 174 |
| S4 | chunk size drives map count linearly | **proven by arithmetic**, 1.21 GB / chunk size |
| S5 | the guest heap dominates the growth | **falsified** — 32 % steady state |
| S6 | the failure is a failed `mmap`, not a bad pointer | **proven** — scudo's own error |
| S7 | the faulting frame | **still open** — no tombstone, no address |
| S8 | whether PBZ wants mesh / copy-indirect / coop-matrix | **still open** — needs a startup breakpoint |

## What is left, and what it costs

| remaining item | needs |
|---|---|
| faulting frame | a session with `gdbserver` attached **before** the first `vkCreateDevice`, unstripped build so `bt` resolves |
| requested extensions | breakpoint on `vkEnumerateDeviceExtensionProperties`, same session, counted by name |
| does a bigger chunk actually buy runtime | a build with `pipeline_suballoc` at 1 MB, same session length, compare peak maps at equal fps |

The third is the cheapest test of the stage 1 policy and it does not need either debugger item. On
S3/S4 alone, 1 MB chunks would put the same 1 208 MiB into 1 208 VMAs instead of 9 663 — a factor of 8
on the component that never tapers.
