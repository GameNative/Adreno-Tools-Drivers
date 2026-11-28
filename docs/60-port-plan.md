# 60 — Plan: beat both drivers

The goal is not parity with `Rutabaga-26.10.10`. It is a driver that beats ours **and** theirs. That
changes what to port and what to invent: this file starts from where each side is ahead, keeps both
advantages, and adds a third that neither has.

## Where each side stands, measured

Three axes. Everything below is from the two ELFs (`20-differences.md`) or from a device run.

### Correctness and robustness — **we lead**

| capability | rutabaga | ours |
|---|---|---|
| 64-bit `KGSL_MEMFLAGS` path (`GPUOBJ_ALLOC`) | **no** — bit 32 silently dropped by `GPUMEM_ALLOC_ID` | **yes** |
| `NO_32B_ROLLOVER` narrowed to IB1 only (`cc656a6ce1e`) | **no** — every IB flagged | **yes** |
| gen-8 KGSL context recovery (`kgsl_replace_context`, `kgsl_context_abandoned`, `kgsl_sync_error`) | **no** | **yes**, 0x358 B |
| process-wide memory budget (`vk_memory_budget_acquire` / `_release`) | **no** | **yes**, 0x21c B |
| calibrated timestamps (`VK_KHR_calibrated_timestamps`) | no | **yes** |
| VBO alias for IB memory | no | no — the probe that added it is deleted; it cost two extra kernel objects and six ioctls per IB BO |

Their driver allocates every BO through `IOCTL_KGSL_GPUMEM_ALLOC_ID`, which cannot carry bit 32, so
the rollover workaround it appears to request never reaches the kernel. It also has no context
recovery on gen 8 and no per-process memory accounting. **Porting any of that from them would be a
regression.**

### Memory handling — rutabaga leads, and neither is tuned for this device

| allocator | upstream / ours | rutabaga |
|---|---|---|
| `pipeline_suballoc` | 128 KB | **256 KB** |
| `shader_suballoc` | does not exist; shaders share `pipeline_suballoc` | **128 KB, separate** |
| `kgsl_profiling_suballoc` | 128 KB | 128 KB |
| `event_suballoc` | **`getpagesize()` = 4 KB** | **4 KB** |
| `vis_stream_suballocator` | **`getpagesize()` = 4 KB** | **4 KB** |
| `trace_suballoc` | 512 KB | 512 KB |

Two facts about the ceiling decide what "better" means here.

**1. The tunable budget is far smaller than the total.** A measured Rutabaga session at
`vm.max_map_count = 65 530`:

```
t=0      maps 21 750      <- guest VirtualAllocs, FEX, zink, wine. Not turnip's to give.
t=698    maps 29 721
peak     maps 30 838
```

Of ~30 k mappings, **~21.7 k exist before the game does any driver work**, and only ~8 k accumulate
over eleven minutes of play. Driving turnip's churn to zero lands at ~22 k, not zero. Meanwhile the
failing builds reach **65 530** — about 43.8 k of churn, roughly 5.5× rutabaga's. So a large real
difference in per-frame allocation behaviour exists, and the suballocator layout alone does not
plausibly account for 5.5×.

**2. Bigger chunks are strictly better on this device, and nobody has done it.** A suballocator
chunk is one BO is one VMA. The trade is mapping count against RSS held by a partly-used chunk. This
device has ~18 GB of free RAM and a hard 65 530-mapping cap — the opposite of the ratio the upstream
defaults were chosen for. Rutabaga doubled one allocator; **both drivers still give `event` and
`vis_stream` 4 KB chunks**, the worst case: a chunk that fills after a handful of allocations, so
nearly every refill is a fresh BO and a fresh mapping.

That is the third lever, and neither side has pulled it.

### Features — rutabaga leads

239 functions we do not have, 295 we have that they do not, over 7 298 shared names. Only **80** are
vendor features, totalling **65 308 B = 1.6 % of their `.text`**:

| group | functions | bytes |
|---|---|---|
| mesh and task shader emulation | 30 | 31 212 |
| cooperative matrix | 5 | 12 264 |
| copy-memory-indirect | 12 | 8 912 |
| ir3 misc (barycentric, i2i narrowing, carry evaluation, A725 quirk) | 17 | 5 696 |
| barycentric inputs at an offset | 5 | 3 556 |
| KGSL native timelines | 9 | 2 280 |
| gralloc mapper runtime | 2 | 1 388 |
| **total** | **80** | **65 308 = 1.6 %** |

The other 159 are noise: 9 newer-upstream functions emitted out-of-line in theirs
(`nir_lower_memcpy`, `nir_lower_task_shader`, `nir_format_unpack_11f11f10f`, `expand_rpt`, …) and
150 inlining drift (`r2d_dst_buffer`, `r3d_common`, `resolve_sysmem`, `tu_store_gmem_attachment`,
`emit_rb_ccu_cntl`, `tu_sw_multiview_draw`) — all present in our tree, just inlined.

## The Android NDK surface, measured

Both drivers declare the identical platform dependency set — there is no NDK link difference to
close:

```
DT_NEEDED (identical):  libc.so libdl.so libhardware.so liblog.so
                        libm.so libnativewindow.so libsync.so libz.so
```

| surface | rutabaga | G | note |
|---|---|---|---|
| AHardwareBuffer import (`vk_android_import_anb`) | yes | yes | `AHardwareBuffer_*` from `libnativewindow` |
| AHB export (`GetMemoryAndroidHardwareBufferANDROID`) | yes | yes | |
| external semaphore via `sync_file` | yes | yes | `libsync` `sync_merge` / `sync_wait` |
| gralloc backend | `u_gralloc_mapper_runtime_create` | `u_gralloc_aimapper_create` | **different, and neither is upstream's** |
| `dlopen("libui.so")` | **yes** | no | private platform library |
| KGSL native timelines | yes | **no** | kernel uAPI, not NDK |
| build target | Android 34, minApi 28 | Android 35, minApi 28 | one API level apart |

## Where the changes live: commits on `port-gamehub`, not patches

The current stack is applied at build time — two `.patch` files and eight Python rewriters that do
string substitution over a fresh clone. That works, and it is the wrong container for the work ahead.

**The tree is the deliverable, not the patch.** Mesa has a local branch for it:
`/data/workspace/Projects/mesa`, branch `port-gamehub`. Every change from here on is a commit on
that branch. `patches/` in this repo becomes the historical record of how the stack was discovered,
not the thing that produces a driver.

### Why this is not cosmetic

| problem with the current container | what commits give instead |
|---|---|
| `replace()` fails on a bumped upstream with a `WARNING` line that is easy to miss, and the build proceeds with a half-applied stack | `git rebase` stops on a real conflict and names the commit |
| eight rewriters, ~1 000 lines of Python, must be maintained against every upstream bump | the diff *is* the maintenance — no second representation to keep in sync |
| a patch has no intent, no ordering, no rationale | `git log -p` carries the why, per concern |
| reproducing a build means a commit hash **plus** a stack of files that changed underneath it | a build is a commit hash |
| `TU_SUBALLOC_PATCH` existed only because the tree could not express a suballocator variant | branches and commits express variants natively — the switch is gone and the three files it drove are deleted |

The rewriters are also where three of this study's wrong turns came from: a `replace()` anchor that
matched in the wrong place, a `WARNING` that scrolled past, and a patch that silently stopped
applying to the region it was written for.

### Verified before planning it

The stack still applies to the **current** `port-gamehub` head, `674c54fd70e`, which is four commits
past the base every build so far used (`497c9e9ef42`) and touches no freedreno code:

```
git apply --check patches/a8xx/0001-device-compatibility.patch     -> applies
git apply --check patches/a6xx/0002-kgsl-context-recovery.patch    -> applies
eight rewriter anchors (GPUId, a8xx_vpc_cache_sm, u_gralloc.h/.c,
  REG_A8XX_RB_RESOLVE_CNTL_5, "return 8 + 5 * num_rts;", ...)      -> present
```

So the migration is a replay onto a newer base, not a port.

### The commit series

Seven commits replay the applied stack as it stands today, on `port-gamehub` at `674c54fd70e`:

| # | commit | replays | stat |
|---|---|---|---|
| 1 | `730a7b79414` `tu: A8xx device table entries and GMEM fallback` | `a8xx/0001-device-compatibility.patch`, `apply_a8xx_gpus.py`, `a8xx_gpu_ids.py` | 3 files, +17 −2 |
| 2 | `01649ec0304` `tu/kgsl: recover the draw context on gen 8` | `a6xx/0002-kgsl-context-recovery.patch` | 2 files, +217 −32 |
| 3 | `9df2387b7d9` `tu: emit GRAS_LRZ_COLOR_COMP_MASK and RB_RESOLVE_CR_CNTL on A8XX` | `a8xx_lrz_color_mask.py`, `a8xx_resolve_cr_cntl.py` | 2 files, +7 −1 |
| 4 | `2ddbf884d93` `u_gralloc: add an AIMapper backend, detect UBWC without gmsm` | `android/add_aimapper_gralloc.py`, `fix_gralloc_flushall.py` | 6 files, +625 −3 |
| 5 | `5f31fea6d0d` `tu/android: request UBWC-compressed swapchain buffers` | `android/ubwc_swapchain.py`, `u_gralloc.h/.c` anchors | 3 files, +34 −2 |
| 6 | `e432064be28` `ir3: disable early preamble and scalar predicates on A7xx gen 1` | `apply_a7xx_gen1_quirks.py` | 1 file, +2 |
| 7 | `7d37be8446c` `android: fixes needed to build the stub with NDK r29` | `apply_android_ndk_fixes` | 4 files, +5 −6 |

17 files, +907 −46 against `674c54fd70e`. Commit 7 exists because the rewriters it replaces ran in
`main()` after the patches, in build-script space rather than source space — it had no patch file and
so was invisible as a "stack member" until the replay had to account for it.

Then one commit per plan item, so a bisect lands on a feature rather than on a stack position.

Ordering follows the change, not the directory: 1–3 are independent, 4 is where the gralloc
decision lands, 5 is inert on A830 and last because it is the least defensible of the five.

### Build from the branch

`build_turnip.sh` gains a branch mode that replaces the clone-and-patch path:

```sh
MESA_REPO=/data/workspace/Projects/mesa MESA_BRANCH=port-gamehub DRIVER_NAME=GN-Turnip-Rutubaga-V27-H PYTHONPATH=$PWD/turnip_workdir/pydeps bash build_turnip.sh
```

`prepare_workdir()` already does `git init` + `fetch` + `checkout --detach FETCH_HEAD`; the only
change is choosing the remote — a local path rather than `gitlab.freedesktop.org` — and skipping
`apply_unified_patches()` entirely. `MESA_COMMIT` keeps working for a pinned upstream build, so the
two modes coexist and the old one stays available for a bisect.

### The gate on the migration

Replay is only correct if it produces the same driver. Build **H** from the branch and **Hpatch** from
the patch stack at the same base `674c54fd70e`, then compare. Two builds that embed different commit
shas can never be byte-identical, so the gate is on the instruction stream, not the file.

**Passed.** Measured:

```
same size 8 420 560 B, same section sizes  .text 4 100 400  .rodata 3 054 660  .data 10 360
differing bytes      .text 6 617    .rodata 187 046    .data 47
instructions         1 026 583 each, same count, same order
operands differing   10 030 add (pc-relative) · 34 adrp · 1 mov/movk pair
after masking those  0 differences
embedded version     H      "Mesa 27.0.0-devel (git-7d37be8446)"
                     Hpatch "Mesa 27.0.0-devel (git-674c54fd70)"
```

Every differing operand is a relocated address into `.rodata`; the lone `mov w8,#0x3634` +
`movk w8,#0x29` builds `0x293634` = 2 706 996, which is inside a 3 054 660-byte `.rodata`. The cause
is the embedded commit sha: a different sha reorders the linker-merged string table, every string
address moves, and that alone accounts for the `.rodata` and `.data` deltas. Mask the PC-relative
immediates and the disassembly is identical.

Both modes are also **reproducible**: two builds of the same tree give the same md5
(`e908819f…` branch, `694d35f6…` patch), and wiping `build-android-aarch64` between builds changes
nothing, so the delta is not build-dir contamination.

Two lessons worth keeping:

- **A byte-diff gate on two builds with different version strings is the wrong gate.** It reported
  6 617 "unexplained" `.text` bytes against F's 872 and looked like a broken replay; it was a
  string-table shift. Compare instruction streams with PC-relative immediates masked.
- **The marker set is too coarse to be a gate.** Every string marker matched while the files differed
  by 187 046 bytes, and F-vs-H was *smaller* than same-base H-vs-Hpatch — a clue that took a
  disassembly to read correctly.

## The plan

### Stage 0 — measure what nobody has measured

Everything downstream is a guess until these exist. Three numbers; results in
`70-stage0-measurements.md`.

| what | how | status |
|---|---|---|
| **our driver's map trajectory** | sample `wc -l /proc/<pid>/maps` every 5 s for a full session, exactly as was done for rutabaga | **done** — 28 182 → 65 771 in 1 401 s, dies at the ceiling; kgsl 43 % of growth, 86 % of that one allocator |
| **the faulting frame** | gdb attached before the first `vkCreateDevice`, `handle SIGSEGV stop print pass`, capture `bt` + `info registers pc` | **open** — the death left no tombstone and no address; wine caught the fault, then failed to dispatch it. Needs an unstripped H and a debugger present from startup |
| **PBZ's requested extensions** | breakpoint on `vkEnumerateDeviceExtensionProperties`, same session | **open** — same session as above; decides whether mesh (31 KB, one prior failure) is worth porting at all |

What stage 0 settled early, and what it cost to know: the death is a failed `mmap` at the ceiling
(`scudo: internal map failure`), not a bad pointer inside `vkCreateComputePipelines`. The earlier
"7X % of the precache in vkCreateComputePipelines" reading was the *next* caller to touch the failed
allocation, not the fault.

### Stage 1 — memory, and beat them at it

Not "copy rutabaga's 256 KB" — a chunk-size policy derived from this device's constraint, applied to
every allocator:

| allocator | now (both) | proposed | reasoning |
|---|---|---|---|
| `pipeline_suballoc` | 128 KB / rutabaga 256 KB | **1 MB** | the precache creates thousands of PSOs; 8× more state per BO |
| `shader_suballoc` | absent / rutabaga 128 KB | **512 KB, separate** | keeps the two lifetime classes from retiring each other's chunk; the split is real even though it is not the whole story |
| `event_suballoc` | 4 KB | **64 KB** | 4 KB is pathological — fills in a few allocations |
| `vis_stream_suballocator` | 4 KB | **64 KB** | same |
| `kgsl_profiling_suballoc` | 128 KB | 128 KB | already sane |
| `trace_suballoc` | 512 KB | unchanged | utrace only |

Cost is RSS: a 1 MB chunk × a few hundred orphans is hundreds of MB against 18 GB of headroom.

**Stage 0 revised this section from a policy into a measurement.** What it changed:

- The 128 KB → 1 MB step is now arithmetic on a measured histogram, not a preference: 1 208 MiB of
  live pipeline state was 9 663 VMAs at 128 KB, and would be 1 208 at 1 MB (`70-stage0-measurements.md`).
- `shader_suballoc` stays worth splitting, but not as the fix — `tu_shader.cc:3266` draws from
  `pipeline_suballoc` too, so a split changes which allocator's lifetime class retires a chunk, not
  how many chunks exist.
- **The free-list moves ahead of the whole table.** Zero of 11 174 kgsl mappings were freed in a whole
  session, because `tu_suballoc_bo_free` only recycles when `refcnt == 1` and `cached_bo` is empty —
  never true while PSOs hold their chunks. Bigger chunks buy a factor of 8 on the count; recycling
  buys the streaming sessions after that.
- **The guest heap dropped out of scope.** It is 32 % of the growth and it tapers; the driver is 43 %
  overall and 71 % late. `HEAP_MAX_GROW_SIZE` is not worth a build.

Two things **not** to do, both tempting and both wrong:

- **Do not adopt rutabaga's `kgsl_bo_init`.** It drops bit 32. Ours is correct.
- **Do not re-add the VBO alias for IB memory** unless a measurement shows IB frees hanging. It
  costs two kernel objects and six ioctls per IB BO, and rutabaga does without it.

### Stage 2 — features, cheapest first

| item | funcs | bytes | why here |
|---|---|---|---|
| **P1 KGSL native timelines** | 9 | 2 280 | smallest, self-contained, on the submit path where fd churn lives. Probe-gated by `kgsl_native_timeline_supported`, so it degrades to the existing `sync_file` path |
| **P2 `VK_KHR_copy_memory_indirect`** | 12 | 8 912 | self-contained, no pipeline or presentation interaction, and a capability the title can observe |
| **P3 gralloc backend** | 2 | 1 388 | a decision, not a port — see below |
| **P4 barycentric inputs at offset** | 5 | 3 556 | compiler correctness; changes generated code for every FS, so needs a visual differential |
| **P5 cooperative matrix** | 5 | 12 264 | only if Stage 0 shows a title wants it |
| **P6 mesh and task emulation** | 30 | 31 212 | largest, least testable, one prior failure — see the warning |

#### P1 detail

```
kgsl_native_timeline_supported(int fd)          probe: does this KGSL support timelines?
kgsl_signal_timelines_cpu(tu_device*, kgsl_timeline_val*, unsigned)
kgsl_wait_syncs_init(kgsl_wait_syncs*, vk_sync_wait const*, unsigned, kgsl_timeline_val*)
vk_kgsl_timeline_{init,finish,get_value,signal,wait,wait_many}
```

KGSL kernel uAPI (`IOCTL_KGSL_TIMELINE_*`, `SYNCOBJ_*`). Replaces `sync_file` fences with timeline
objects, so a submit waits on an integer comparison instead of importing an fd. Removes a category
of fd churn on a title that submits thousands of times a second. Does **not** touch pipeline
creation. ~350–450 LoC. Risk medium — the submit path, so wrong means hangs, not errors.

#### P2 detail

`tu_CmdCopyMemoryIndirectKHR` and `tu_CmdCopyMemoryToImageIndirectKHR` for chips 6/7/8,
`tu_get_copy_memory_indirect_pipeline`, `build_copy_memory_to_image_indirect_fs_shader` (0x2ad0),
five `indirect_copy_*` NIR helpers. Upstream: none, ever. ~700–900 LoC, mostly the two command
implementations and the shader builder. Risk medium-low.

#### P3 — the gralloc question, properly

Upstream has five backends and picks by type: Cros, **IMapper** (`u_gralloc_imapper_api_create` from
`u_gralloc_imapper4_api.cpp` / `imapper5_api.cpp`), libdrm, Qualcomm, fallback. Our tree replaces
IMapper with a home-grown backend:

```
patches/android/add_aimapper_gralloc.py + patches/android/aimapper/u_gralloc_aimapper.c
→ u_gralloc_aimapper_create, aimapper_get_buffer_basic_info, aimapper_get_buffer_color_info
→ source asserts U_GRALLOC_TYPE_AIMAPPER exists in u_gralloc.h
```

GameHub instead has `u_gralloc_mapper_runtime_create` + `mapper_runtime_get_buffer_basic_info` and
opens `libui.so`. **Neither is upstream.**

`libui.so` is a private platform library. A driver shipped through AdrenoTools is loaded *into the
app process*, and an app cannot resolve `libui.so` by basename on modern Android. Their success on
this device does not generalise — copying it would make our driver worse everywhere else.

The right move for a driver meant to be better: get onto upstream's IMapper path and delete the
private backend. The gate is concrete — `u_gralloc_get_buffer_basic_info` must return identical
stride, format and UBWC flags from both backends for the same buffer. If it does not, that
difference is *why* the aimapper patch exists, and fixing it is worth more than the port.

#### P6 — the mesh warning

Do not start this because it is the biggest feature. It has been attempted once in this tree and
failed, and rutabaga's implementation is a **different design**: their own lowering
(`tu_nir_prepare_mesh`, `tu_nir_lower_mesh`, AQE metadata, per-intrinsic output address) versus our
discarded ring-and-chunk-tables. Porting it means writing a third implementation from symbol names
plus one design sketch — and it is the only port item on the `vkCreateComputePipelines` path where
our driver actually dies, so a mistake there is indistinguishable from the bug being chased. 2 000+
LoC across `tu_mesh.cc`, `tu_nir_lower_mesh.c`, `tu_cmd_buffer.cc`, `tu_pipeline.cc`, `tu_device.cc`,
`nir_intrinsics.py` and ir3. Start only with a faulting frame that points at mesh.

#### P7 — verify before porting

Symbols that appear only in rutabaga but look like generated-table or inlined-helper artefacts:

```
ir3_ATOMIC_INC, ir3_DSX_3D, ir3_DSY_3D        (ir3 opcode enum names — generated)
is_unsigned_multiple_of_{2,4,8,16,32,64}       (inline helpers — inlined in G)
evaluate_uadd_carry, evaluate_usub_borrow       (ir3 RA — check ir3_ra.c)
lower_i2i8, lower_i2i16                         (ir3 NIR — check ir3_nir.c)
ir3_retrieve_variant, ir3_store_variant         (disk cache)
tu_init_cmdbuf_start_a725_quirk                 (A725 only — inert on A830)
snippet__instruction_44                         (generated disassembler)
```

### Stage 3 — the two things that would genuinely make us better than both

Neither side has these, and both are cheap relative to their value.

**1. A suballocator free-list instead of one `cached_bo`.** `tu_suballocator` holds a single
recycled BO and reuses it only if the new allocation fits. Under interleaved lifetimes — which is
exactly what a precache is — that misses constantly. A small per-size-class free-list turns most
refills into reuse with no extra RSS. This dominates every chunk-size tuning argument, and it is the
real upstreamable fix. It also explains why build C, which reproduced rutabaga's chunk sizes
exactly, did not reproduce its memory behaviour: the sizes were never the mechanism.

**2. A mapping budget, not just a byte budget.** We already carry
`vk_memory_budget_acquire` / `_release`, which rutabaga lacks. Extending it to account mappings as
well as bytes lets vkd3d make allocation decisions against the *binding* limit for this device — the
65 530 count — instead of against a byte budget that will never be what kills us.

## Staged execution, as commits on `port-gamehub`

Every stage lands as commits on the branch; a build is a commit hash, and the gate is what makes the
next stage legitimate.

| stage | lands as | gate before moving on |
|---|---|---|
| **M — migrate** | 5 commits replaying the applied stack, plus `MESA_BRANCH` in the build script | build H from the branch matches F's `.text`/`.rodata` sizes and marker set, or every difference is explained |
| **0 — measure** | no commits | our map trajectory sampled; G's faulting frame captured; PBZ's extension list read |
| **1 — memory** | `tu: raise suballocator chunk sizes for a 65530-mapping ceiling`, then `tu: recycle suballocator chunks through a free list` | map slope falls below rutabaga's 11.4 maps/s at equal fps |
| **2 — features** | one commit each: `tu/kgsl: native timeline sync objects`, `tu: implement VK_KHR_copy_memory_indirect`, `tu/android: move to the upstream IMapper gralloc backend` | timelines probe true and submits still fence; indirect copy executes; gralloc basic-info identical across backends |
| **3 — compiler** | `ir3: lower barycentric inputs at an offset`, then cooperative matrix if wanted | visual differential, then a correctness test |
| **4 — the big one** | `tu: mesh and task shader emulation through NIR lowering` | only if Stage 0 says the fault is mesh-adjacent |

**M comes first and is not a formality.** Until the branch reproduces F, there is no baseline to
regress against and every later commit is judged against a moving target. It is also the cheapest
stage: the stack already applies to the current head, verified above.

Stage 0 is not a formality either. Two items (P5, P6) are large enough that building them blind
would cost more than the entire investigation so far, and one has already failed once.

## What this plan will not do

It will not close the lineage gap: the trees are 82–294 freedreno/vulkan commits apart, plus
whatever GameHub configures at build time that leaves no symbol in the driver.

It also will not make PBZ pass by itself. Stage 0 exists because the crash cause is still unknown,
and the sequencing that follows from that is **Stage 0 → Stage 1 → Stage 3**, with features in
parallel only where they are cheap. If the backtrace lands in the shader-upload path, Stage 1 is
wasted effort and Stage 3's free-list becomes the priority instead. If it lands in allocation,
Stage 1 is the whole answer.
