# 30 — Verdicts

One row per question, with the evidence that settles it. "Proven" means a fact about code or a
binary. "Falsified" means it was the working theory and an experiment killed it. "Open" means no
test has yet decided it.

## Proven

**V1 — rutabaga's suballocator layout is 256 KB pipeline chunks plus a private 128 KB shader
allocator.** Decoded from `tu_CreateDevice` call sites `0x98be94` and `0x98beb4`; upstream has one
128 KB allocator. Full table in `20-differences.md` §1.

**V2 — rutabaga never gets low-4 GB BO placement.** It sets `NO_32B_ROLLOVER` on
`pipeline_suballoc`, but its `kgsl_bo_init` is 456 instructions with zero 64-bit flag handling, and
the only allocation ioctl it contains is `IOCTL_KGSL_GPUMEM_ALLOC_ID` (`0xc0300934`), whose flags
field is 32 bits. `KGSL_MEMFLAGS_FORCE_32BIT` is bit 32, so it is dropped. The `GPUOBJ_ALLOC`
string it carries is referenced only from `kgsl_sparse_vma_init`. Evidence: `20-differences.md` §2.

**V3 — rutabaga implements mesh shader emulation, and it is not the implementation our patch
stack used.** 12 distinct implementation functions through `tu_nir_lower_mesh` /
`mesh_output_address` / `emit_mesh_aqe_metadata_init` / `tu_mesh_draw_begin/end` /
`lower_mesh_intrinsic`, with code only for `(chip)8`; ours used `tu_mesh_ring` and chunk tables. No
shared mesh symbol beyond the `CmdDrawMeshTasks` entry points. Upstream has neither at any commit.
Evidence: `20-differences.md` §3.

**V4 — rutabaga implements `VK_KHR_copy_memory_indirect`; we and upstream do not.** Eight
`tu_CmdCopyMemory*` template instantiations plus `tu_get_copy_memory_indirect_pipeline` and the
embedded SPIR-V. We have only `vk_tramp_*` dispatch stubs. Evidence: `20-differences.md` §4.

**V5 — the map-count ceiling is unreachable on rutabaga and is exactly what kills us.** A measured
Rutabaga session reached `maps 21 750 → 29 721` (peak 30 838) against `vm.max_map_count = 65 530`, at
11.4 maps/s, over 11 minutes, with **zero** Vulkan errors — it would need another ~50 minutes to reach
the wall. A measured session of H goes `28 182 → 65 771` in 1 401 s at 26.8 maps/s and **dies at
65 771**. Evidence: `70-stage0-measurements.md`.

**V6 — the failing builds die on a failed `mmap`, not on a bad pointer.** The 21:57 run showed
`realloc(...) failed: returning null pointer` ×6 and then `vkCreateGraphicsPipelines Exception
0xc0000005` ×6; the measured H session shows `scudo: Can't populate more pages for size class 33296`,
then `Scudo ERROR: internal map failure (error desc=Out of memory)`, then wine failing to dispatch the
SEH frame. In both, the Vulkan entry point is the **first caller to touch the failed allocation**, not
the fault. `tu_CreateComputePipelines<(chip)8>` being within 5 % of rutabaga's is therefore not
evidence about the failure at all. Evidence: `70-stage0-measurements.md`.

**V7 — the base bump to `497c9e9ef42` fixes a real null dereference that is not this crash.**
Pre-fix, a complete graphics pipeline linked with static rasterizer discard and no FS library
leaves `shaders[MESA_SHADER_FRAGMENT]` NULL, and `tu_pipeline_builder_build` dereferences it at the
`per_view_viewport` computation while line 4022 of the same file guards the identical expression.
Compute pipelines never enter that path, so it cannot explain the precache failure. Evidence:
`10-drivers.md`.

## Falsified

**F1 — "rutabaga needs fewer VMAs, and that is why it survives."** The *mechanism* claimed was wrong
twice over: the suballocator layout that would produce fewer BO allocations was reproduced exactly in
a build that still failed at 7X %, and a measured rutabaga session never came near the ceiling. But
the *conclusion drawn from that* — that memory is not the failure — is now also wrong: H dies at
65 771 mappings, and 86 % of its KGSL mappings are one allocator's chunks. Rutabaga survives because
it accumulates mappings **2.3× slower** (11.4 against 26.8 maps/s), not because it uses less memory in
some unexplained way. The memory profile difference is real (6 514 MB against 9 200 MB) and so is the
causal link to survival time; what was falsified is only the original suballocator-chunk explanation.

**F2 — "`NO_32B_ROLLOVER` / `FORCE_32BIT` low-4 GB placement is what redeems rutabaga."** See V2:
the flag has no effect in the driver that works. A flag that does nothing cannot be the thing that
saves it. (In *our* build the flag does fire, because we carry `df911094d36`; a patch existed to
measure whether it hurts — it was built once as build D, produced a 31-byte delta, and was not worth a
session. It was one of three files added here and later deleted, and never was a candidate for
rutabaga's advantage.)

**F3 — "rutabaga has no mesh support, so removing mesh from our build isolates the difference."**
It does have mesh (V3). The experiment removed a feature the working driver also carries, so its
result cannot discriminate. It still produced a useful fact: mesh **absence** does not fix the
crash.

**F4 — "the suballocator split is the fix."** Same evidence as F1. The split is proven present and
proven non-causal.

**F5 — "the crash is GPU preemption / device lost."** The `Fault id` / `Suspended GMU` counters that
a genuine preemption fault leaves behind did not move across these runs, and the failing calls are
host-side pipeline creation, not submissions.

## Open

**O1 — which function actually faults.** This is the blocker for everything else. No build of ours
had symbols, so the only evidence was the Vulkan entry point. G (`10-drivers.md`) exists to answer
it: one gdb session with `handle SIGSEGV stop print pass`, then `bt` and `info registers pc`.

**O2 — whether a *correct* mesh emulation is what lets rutabaga through.** Untestable without
GameHub's source or a third implementation. Deprioritised until O1 says the fault is mesh-adjacent.

**O3 — whether `VK_KHR_copy_memory_indirect` changes which path PBZ takes.** Cheap to observe:
break on `vkEnumerateDeviceExtensionProperties` in a G session and read what the game asks for.

**O4 — whether the cause is simply the lineage gap.** 82–294 freedreno/vulkan commits, or 8 629
commits in total, sit between rutabaga's fork window and our base. The way to halve this is a
`mesa-26.3.0` baseline build: if the tag passes the precache, the cause is in `main`'s post-October
work; if it fails, the cause is in the Android/A8XX recipe and only a handful of patches remain.

**O5 — the direction of the `VkMemoryBudget` difference.** `process_heap_usage.py` exists in the `v40`
recipe and is no longer applied; upstream later replaced that approach with `a5b7ecdf797`. A tighter
reported budget could make vkd3d allocate fewer larger blocks or churn through more small ones.
It points the wrong way to explain rutabaga's lower RSS (rutabaga uses *less* memory, and it has no
such patch), so it is probably a contributor to the *other* builds' higher usage rather than an
explanation of anything.

## What would change the verdict list fastest

| experiment | settles |
|---|---|
| gdb on G, capture the SIGSEGV frame | O1 — and then O2 by file name |
| breakpoint on `vkEnumerateDeviceExtensionProperties` in the same session | O3 |
| `mesa-26.3.0` + gralloc/WSI rewriters only, played once | O4 — halves the search space either way |

Each is one device session or one two-minute build. Nothing else in this study can be advanced by
reading source, and no further patch permutation is worth a run before O1 is answered.

The feature gap is quantified separately in `60-port-plan.md`: 80 vendor functions totalling
1.6 % of rutabaga's `.text`. That is small enough to port and too small to explain a behavioural
difference of this size on its own, which is why O1 comes first. On two of the three axes we
already lead — 64-bit KGSL flags, IB1-only rollover narrowing, gen-8 context recovery, and a
per-process memory budget — so the plan's goal is to keep those and beat them on memory and
features, not to imitate them.
