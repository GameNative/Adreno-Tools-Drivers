# 40 — The patch stack

`patches/` holds **24 files: the 23 that came with the recipe, untouched, plus one we added.**
Nothing from upstream's set was removed or edited — the whole stack is still here to read, and only the
line that mattered is new.

| | count | what |
|---|---|---|
| applied by `build_turnip.sh` | 11 | 10 from the recipe + `tu-suballoc-pipeline-1m.patch` |
| support, imported or copied in | 2 | `a8xx/mesa_edit.py`, `android/aimapper/u_gralloc_aimapper.c` |
| present, not applied | 11 | the recipe's own, left in place and explained below |
| **total** | **24** | |

The eleven not applied are not broken and not deleted — they are the recipe's, kept as they came. They
are simply not part of this build: two re-arm a documented hang or corrupt tiled images, six advertise
a `VK_EXT_mesh_shader` upstream has never implemented, and three do nothing on A830. The reasons are in
`## Present, not applied` below so nobody has to diff them to find out.

Three files were added during the suballocator investigation and later deleted, because keeping them
would have been keeping a menu of unmeasured builds. They are in `## Deleted, and why`.

## Applied

| patch | what it does | reaches A830? |
|---|---|---|
| `a8xx/0001-device-compatibility.patch` | adds a `disable_gmem` boolean to `fd_dev_info` and forces sysmem rendering when set | **inert** — the property is `false` for A830 (it is injected only for A810 and A829) |
| `a8xx/apply_a8xx_gpus.py` | device table: adds `disable_gmem` for A810/A829, adds missing KGSL chip ids, applies the A825 VPC profile from Mesa MR !46716 | yes, indirectly — it is what makes the A8xx table complete |
| `a8xx/a8xx_gpu_ids.py` | adds missing A810/A812/A829/A840/A850 KGSL chip identifiers without replacing GPU definitions | yes, table-level |
| `a7xx/apply_a7xx_gen1_quirks.py` | A7xx gen-1 quirks | no |
| `android/fix_gralloc_flushall.py` | gralloc flush-all behaviour | yes, Android path |
| `android/add_aimapper_gralloc.py` | IMapper v5 gralloc support (`u_gralloc_aimapper.c`) | yes, Android path |
| `android/add_ubwc_swapchain_usage.py` | adds the swapchain usage bit UBWC needs | yes, Android path |
| `a6xx/0002-kgsl-context-recovery.patch` | KGSL context recovery for gen 6 **and gen 8** — replaces the context on `EPROTO`/`EDEADLK` instead of failing the submission | **yes** — this is active on A830 |
| `a8xx/a8xx_resolve_cr_cntl.py` | puts `RB_RESOLVE_CR_CNTL = 1` into the `a8xx_base` preamble register list | **yes** — `a8xx_base` is the block A830 inherits |
| `a8xx/a8xx_lrz_color_mask.py` | sizes the blend state for `GRAS_LRZ_COLOR_COMP_MASK` and emits the per-MRT write masks on A8XX | **yes** |
| `common/tu-suballoc-pipeline-1m.patch` | raises `pipeline_suballoc`'s chunk from 128 KB to 1 MB — **the one addition, one line, and the only change that makes the driver run the game** | **yes** — see `80-stage1-chunk-size.md` |

`tu-suballoc-pipeline-1m` is first in importance and last in the file only because the stack is listed
in discovery order. It is applied unconditionally, and `build_turnip.sh` asserts afterwards that the
1 MB constant landed in `tu_device.cc` — so an edit that reverts or overrides it fails the build
instead of shipping silently.

Only that one has a *measured* effect. The other ten are justified by what they touch, not by a
session; the 1 MB chunk is the one that moved the driver from dying at 23 minutes to running 59.

Two switches remain:

| switch | what it does |
|---|---|
| `MESA_SYM=1` | `-g` + `-Dstrip=false`; produces a 66 MB driver with full DWARF, needed for any `bt` |
| `DRIVER_NAME=<name>` | output zip and `meta.json` name; default `GN-Turnip-V27` |

G is the plain ten-file stack at `497c9e9ef42` with `MESA_SYM=1` and no suballocator patch — it
predates `tu-suballoc-pipeline-1m` and still dies in the precache, which is what made it useful as the
faulting-frame target.

## Present, not applied

The recipe's own files, left exactly as they shipped. Dropping them from the build list was a judgement
about correctness, reach, or feature surface — never about convenience, and never a reason to delete
them.

### Wrong — these restore a defect

**`a6xx/0001-revert-d32s8-late-z-workaround`** deletes the live upstream guard
`/* A630/A650 hangs with this combination of states. */` from `tu_cmd_buffer.cc`. The guard is
`CHIP == A6XX`, so on A830 it does nothing at all — while re-arming a documented hang on the chips
it protects. Its only stated justification was "as in the Turnip R2 recipe", which is not a reason.

**`common/tu-vauzi-mutable-ubwc`** deletes `format_list_has_swaps()` and
`format_list_ubwc_possible()` and keeps UBWC on mutable images whose format list requires a
different tiling. Upstream's own comment on the deleted code explains why it exists: compression
differs per format and `swap` affects how tiled formats sit in memory, so reinterpreting such an
image is wrong. This is a corruption-by-construction patch.

### Feature surface — these change what the driver advertises

**`a8xx/mesh-and-compute/0001` … `0005`.** 0001 advertises `VK_EXT_mesh_shader` on A8XX
(`chip >= 7 && cs_shared_mem_size >= 32 * 1024`, true on A830) and implements it by compiling task
and mesh shaders as **compute** pipelines into a device-wide ring, forcing sysmem for any render
pass containing a mesh draw. 0002 invents mesh resource limits (`maxMeshPayloadAndSharedMemorySize
= 16384 + 28672`) and a half-wave subgroup rule. 0004's bindless invalidate is redundant for the
flush path, where upstream already emits it at `tu_cmd_buffer.cc:422`, but the descriptor-set-bind
path in `tu6_emit_descriptor_sets` has no A8XX invalidate at all — that gap is picked up separately
by `a8xx/0003`, which is applied, and is the only part of 0004 that is not already upstream. 0005
aliases every IB BO through a VBO — two extra kernel objects and six ioctls per BO, which no other
build does; it is applied only when `APPLY_A8XX_IB_ALIAS=1`.

**`a8xx/0002-scope-pipeline-and-mesh-to-a8xx`.** Gates mesh to A8XX (it depends on 0001) and adds
`limit_interpolation`, a hardcoded chip-id list that silently disables `fdm_per_layer` and sample
interpolation on those chips.

Leaving them out is not only "untrusted upstream". It is that this driver would advertise an
extension upstream has never implemented, that the failing call is `vkCreateComputePipelines`
exactly where the emulation creates its pipelines, and that the working reference driver reaches
the same game state through a **different** mesh implementation (`20-differences.md` §3). Leaving
them out did not fix the crash, which is recorded honestly in `30-verdicts.md` — but a patch stack
should not ship a fabricated extension on the strength of one recipe.

### Inert — these do nothing on this hardware

**`a8xx/restore_gen8_profiles.py`** is dead twice over. The `ir3_gpu_profile` table it injects has
no callers: `ir3_effective_reg_size()` is defined and never called, and `ir3_force_double_threadsize`,
`ir3_use_aggressive_const_limits`, `ir3_get_alu_to_alu_delay` and `ir3_get_non_alu_delay` have no
callers either. Its second half adds an "A8xx concurrent binning disabled" gate to
`tu_cmd_buffer.cc`, but that path is already off — `tu_allow_concurrent_binning` defaults to
`false` in `tu_drirc_gen.py` ("the CB is disabled by default because it regresses performance on
desktop games"). A patch that guards an already-false condition changes nothing.

**`a7xx/0001-oneui-ubwc-hint`** enables `enable_tp_ubwc_flag_hint` for `FD740` only.

**`a8xx/apply_a8xx_cat4_rpt.py`** special-cases `0x44041430` and `0x44051431` only.

## Deleted, and why

Three files were **added** here, built once each, and deleted. They are not from the recipe, and each
existed only to answer one question about the suballocator. Keeping them would have left a menu of
options that could only produce unmeasured builds, and with `tu-suballoc-pipeline-1m` in the default
path the `TU_SUBALLOC_PATCH` switch that drove them was deleted too.

| file | build | result |
|---|---|---|
| `common/tu-suballoc-shader-split.patch` | **B** | moved compiled shader BOs to a private 128 KB `shader_suballoc`, md5 `9bc33d70…` — died at 7X % |
| `common/tu-suballoc-shader-split-256k.patch` | **C** | the same split plus `pipeline_suballoc` at 256 KB, i.e. rutabaga's exact layout, md5 `bdf280c4…` — died at the same place |
| `common/tu-d-force32bit-placement.patch` | **D** | added `TU_BO_ALLOC_FORCE_32BIT = 1 << 8`, 31-byte code delta — never ran a session |

Build C is the decisive one: it reproduced the working driver's suballocator layout exactly and still
failed, which is what killed the "rutabaga splits its allocators" theory and left chunk *size* as the
only lever. Build D was not worth a session because rutabaga — the driver that works — has no
`kgsl_flags >> 32` path at all and silently drops the bit, so measuring our own flag against a driver
that cannot express it proved nothing.

## What the stack costs, and what it does not

Leaving those eleven recipe files out of the build shrank the driver by **85 720 B**, from 8 506 216 B
to 8 420 496 B — 1.0 % of the binary, and 84 536 B of that is `.text`. The patch stack was never the
bulk of the difference from rutabaga: the symbol diff in `20-differences.md` shows where the rest of it
lives.

## Recipe provenance

Source: tag **`v40`** of `StevenMXZ/Adreno-Tools-Drivers` (`4b796491db`, 2026-11-23), cloned at
`/data/workspace/Hacking/drivers/Adreno-Tools-Drivers`. At `v40` its `build_turnip.sh` is 223 lines
and `patches/` holds 23 files — 11 `.patch`, 11 `.py`, 1 `.c`. Branch `A8xx` HEAD is 7 commits
further on, is 224 lines, and changes two build inputs, so **quote the tag when quoting a length
or a patch count**. `meta.json` names only the Mesa base commit because the script generates it
from `git rev-parse HEAD`; it says nothing about the stack.

Every one of those 23 files is still in this tree, byte-identical to `origin/A8xx`, plus
`common/tu-suballoc-pipeline-1m.patch`. What changed is only which of them the build applies.

The rewriters are string substitution over the Mesa tree (`mesa_edit.replace`), which is why they
fail loudly with a `WARNING` line rather than silently when upstream layout moves. That failure mode is
also why the stack is now delivered as commits on the `port-gamehub` branch of
`/data/workspace/Projects/mesa` as well: a rewriter that misses its anchor warns and scrolls past,
while a rebase stops and names the file. Migration detail and the fidelity gate: `60-port-plan.md`.
