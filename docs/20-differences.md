# 20 — What actually differs, read off both binaries

Method, for every claim on this page:

```sh
llvm-nm -C -S --defined-only --no-sort <so>     # name -> (addr, size); (chip)N is part of the key
llvm-objdump -d --start-address=.. --stop-address=.. <so>
llvm-readelf -S -W / -n <so>
```

Symbol-set difference over demangled names gives structure. Size ratios on shared names give
candidates, but only after discounting inlining drift (listed at the end). G here is
`GN-Turnip-Rutubaga-V27-G`; both sides are unstripped, which is the only reason any of this is
possible.

```
common           7 298
only in G          295   (129 after filtering to tu_/ir3_/kgsl_/fdl_)
only in rutabaga   239   (104 after the same filter)
```

## 1. Suballocator layout — different, and not the cause

`tu_bo_suballocator_init(suballoc, dev, default_size, flags, name)` maps to `x0, x1, w2, w3, x4` on
AArch64, so `w2` is the chunk size and `x4` the name string. String vaddrs equal file offsets in
`.rodata` on this binary, so the decode is exact.

| # | call site | `w2` chunk | `w3` flags | name |
|---|---|---|---|---|
| 1 | `0x98be94` | **0x40000 = 256 KB** | `0x8b` | `pipeline_suballoc` |
| 2 | `0x98beb4` | **0x20000 = 128 KB** | `0x0b` | **`shader_suballoc`** |
| 3 | `0x98bef0` | 0x20000 | `0x08` | `kgsl_profiling_suballoc` |
| 4 | `0x98bf18` | `getpagesize()` | `0x08` | `event_suballoc` |
| 5 | `0x98bf38` | `getpagesize()` | `0x09` | `vis_stream_suballoc` |
| 6 | `0x98d7c8` | 0x80000 = 512 KB | — | `trace_suballoc` |
| 7 | `0x8e9f88` | 0x20000 | — | `autotune_suballoc` |

Flags word: `ALLOW_DUMP=0x1`, `GPU_READ_ONLY=0x2`, `REPLAYABLE=0x4`, `INTERNAL_RESOURCE=0x8`,
`DMABUF=0x10`, `SHAREABLE=0x20`, `IMPLICIT_SYNC=0x40`, `NO_32B_ROLLOVER=0x80`.

Against upstream (`mesa-26.3.0`, `c5ef4bdfabf2` and `main` all agree, one `pipeline_suballoc` at
128 KB, no second allocator):

| suballocator | upstream | rutabaga | delta |
|---|---|---|---|
| `pipeline_suballoc` | 128 KB, `0x8b` | **256 KB, `0x8b`** | chunk doubled |
| `shader_suballoc` | *does not exist* | 128 KB, `0x0b` | **new allocator** |
| the other five | — | — | none |

The `0x8b` is inherited, not added: `mesa-26.3.0` passes `… | tu_bo_ib_flags(device)` there, and at
that revision the helper flags every IB. Upstream later narrowed it to IB1 only
(`cc656a6ce1e`), whose message states why: on A8XX, placing data shaders read in the low 4 GB
breaks rendering and compute.

**Why it is not the cause.** `tu_suballocator` has one live chunk and one `cached_bo`.
`tu_suballoc_bo_free()` recycles only if `refcnt == 1 && !cached_bo`, otherwise the BO is destroyed;
summed over both allocators, retirements are the same either way, so the split's real effect is
cache-hit rate, not arithmetic. And a build reproducing this layout exactly — 256 KB pipeline
chunk, private 128 KB shader chunk, same flags minus the rollover bit — still dies at 7X %. It
explains rutabaga's memory profile (6 514 MB against 8 400+ MB for the stock layout), not its
survival.

A decoder note worth keeping: a regex sweep that takes "the last `mov` into `w2` within N
instructions" misreads this. The real sequence has `mov w2, #0x40000` at `98be54` and the `bl` at
`98be94`, with unrelated `w2` writes between. Read the instruction block, not a window of matches.

## 2. `kgsl_bo_init` — structurally different, and the flag never fires in rutabaga

| | G | rutabaga |
|---|---|---|
| size | 2 584 B (`0xa18`) | 1 824 B (`0x720`) |
| 6th parameter | `unsigned long` | `unsigned int` |
| `GPUOBJ_ALLOC` branch (`kgsl_flags >> 32`) | **yes** | **no** |
| allocation ioctl used | `IOCTL_KGSL_GPUOBJ_ALLOC` when flags exceed 32 bits | `0xc0300934` = `IOCTL_KGSL_GPUMEM_ALLOC_ID` only |

`KGSL_MEMFLAGS_FORCE_32BIT` is `1ULL << 32` (`msm_kgsl.h:139`). `IOCTL_KGSL_GPUMEM_ALLOC_ID` has a
32-bit flags field, so the bit is **silently dropped**. Scanning rutabaga's `kgsl_bo_init`
(`0xa1f418–0xa1fb38`, 456 instructions) finds **zero** 64-bit flag handling — no `lsr`/`tst`/`orr`
against bit 32 — while G has the branch, because G carries `df911094d36` and rutabaga does not.

So rutabaga asks for low-4GB placement on `pipeline_suballoc` and never gets it. The
`GPUOBJ_ALLOC failed` string it does contain belongs to `kgsl_sparse_vma_init` (referenced at
`0xa21100` and `0xa2117c`), not to BO allocation. **A string is not a code path.**

This matters because it retires the most attractive explanation in the study: if the flag has no
effect in the driver that works, it cannot be what makes it work.

## 3. Mesh shader emulation — rutabaga has it, and it is a different implementation

21 text symbols, of which **12 are distinct implementation functions** and 9 are the three
`CmdDrawMeshTasks` entry points across three chip flavours. Only the `(chip)8` instantiation carries
code — `(chip)6` and `(chip)7` are zero-size aliases at the same address, so the emulation exists for
A8XX and nothing else. There is also an embedded SPIR-V blob (`a8xx_mesh_passthrough_vs`) and a
distinct shader-cache UUID (`mesh_shader_cache_abi`).

```
tu_nir_prepare_mesh(nir_shader*)
tu_nir_lower_mesh(nir_shader*, tu_mesh_shader_layout*, bool, unsigned int)
mesh_output_address(nir_builder*, tu_mesh_shader_layout const*, nir_intrinsic_instr*, nir_def*, nir_def*, bool)
emit_mesh_aqe_metadata_init(nir_builder*, tu_mesh_shader_layout const*, nir_def*)
tu_mesh_shader_layout const* tu_mesh_draw_begin<(chip)8>(tu_cmd_buffer*, tu_cs*)
void tu_mesh_draw_end<(chip)8>(tu_cmd_buffer*, tu_cs*)
void tu_emit_mesh_dispatch_packet<(chip)8>(tu_cmd_buffer*, tu_cs*, tu_mesh_shader_layout const*, ...)
void tu_emit_mesh_view_state<(chip)8>(tu_cs*, unsigned int, unsigned int, unsigned int)
void tu_CmdDrawMeshTasksEXT<(chip)6|7|8>(...)
void tu_CmdDrawMeshTasksIndirect{Count}EXT<(chip)6|7|8>(...)
```

The patch formerly in our tree built mesh a different way: a device-wide ring and chunk tables
(`tu_mesh_ring`, `tu_mesh_emit_ms_chunks`, `tu_mesh_emit_chunk`, `tu_mesh_chunk_args`,
`tu_mesh_build_vs`, `tu_mesh_setup_create`). **The two share no mesh symbol** beyond the three
`CmdDrawMeshTasks` entry points that any implementation must provide.

Upstream has neither. `git log --all` for `tu_mesh.cc`, `tu_nir_lower_mesh` and `tu_mesh_draw_begin`
returns nothing at any commit, and the 26.3 tag has no mesh file at all. Both are vendor ports;
rutabaga's is GameHub's.

Consequence for the investigation: removing our mesh patches did **not** produce a
"rutabaga minus mesh" build, because rutabaga has mesh. Presence is not the discriminator. Quality
could still be — a broken emulation and no emulation might both crash a game that wants mesh,
where a working one would not — but that cannot be tested without writing a third implementation.

## 4. `VK_KHR_copy_memory_indirect` — rutabaga implements it, we do not

| symbol | rutabaga | G |
|---|---|---|
| `tu_CmdCopyMemoryIndirectKHR<(chip)6/7/8>` | yes | **absent** |
| `tu_CmdCopyMemoryToImageIndirectKHR<(chip)6/7/8>` | yes | **absent** |
| `tu_get_copy_memory_indirect_pipeline` | yes | **absent** |
| `copy_memory_indirect_spv` (embedded shader) | yes | **absent** |
| `vk_tramp_CmdCopyMemoryIndirectKHR` | yes | yes — dispatch stub only, no implementation |

Upstream has none of it at `497c9e9`, at `mesa-26.3.0`, or anywhere in history. So this is a second
GameHub-only feature, and it changes the extension set the app sees: a title that queries it gets a
real implementation on rutabaga and nothing on ours, and therefore takes a different copy path.

## 5. The shader upload path is where the trees actually diverge

| function | G | rutabaga | ratio |
|---|---|---|---|
| `tu_upload_shader` | `0xc40` | `0x1170` | **0.70** |
| `tu_pipeline_builder_compile_shaders` | `0x1d28` | `0x22a0` | 0.84 |
| `tu_shader_create` | `0xde0` | `0xf04` | 0.92 |
| `ir3_compile_shader_nir` | `0x2c60` | `0x2f80` | 0.93 |
| `tu_suballoc_bo_alloc` | `0x178` | `0x174` | 1.01 |
| `tu_CreateComputePipelines<(chip)8>` | `0x6a4` | `0x658` | 1.05 |

The precache exercises this path hardest, and it is where the two drivers differ most. Note the last
row: the entry point is within 5 % of rutabaga's, so a fault reported at
`vkCreateComputePipelines` is almost certainly **below** it, in the upload/compile path.

## Drift to discount before concluding anything

Each of these is a refactor between the fork date and `main`, not a semantic change:

- `tu_pipeline_builder_build<(chip)6>` and `<(chip)7>` exist only in rutabaga; in G they are inlined
  into the per-chip callers. `<(chip)8>` exists in both.
- `tu_cmd_render` is `0x34b4` in G against `0x11cc` in rutabaga because rutabaga has a separate
  `tu_cmd_render_tiles`. Same shape for `tu_emit_program_state`, `tu6_emit_vpc_varying_modes`,
  `is_swapped_format<(chip)8>`.
- `store_3d_blit` exists in both with different parameter lists.
- `tu_CmdDraw` / `tu_CmdDrawIndexed` are 0.44× and 0.28× in G because rutabaga routes them through
  `tu_sw_multiview_draw` wrappers that G inlines.
- `kgsl_context_abandoned`, `kgsl_replace_context`, `kgsl_sync_error` are G-only —
  `df911094d36`'s companion error handling.

## Trap: extension name strings prove nothing

`strings -a` finds `VK_KHR_copy_memory_indirect`, `VK_EXT_mesh_shader`, `VK_KHR_maintenance7`,
`VK_KHR_maintenance8`, `VK_EXT_descriptor_heap`, `VK_EXT_shader_object` and
`VK_KHR_robustness2` in **both** binaries, in equal counts, because the Vulkan loader/registry
tables bake every extension name in regardless of what the driver implements. Only the `tu_*`
entry-point symbols distinguish "advertised and implemented" from "name present in a table".
