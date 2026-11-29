# 10 — The two drivers, and the one we build

Everything below is read from the ELFs (`llvm-readelf`, `llvm-nm`, `file`) or from `meta.json`
shipped inside each package. No field here is inferred.

## Identity

| | rutabaga (works) | G (ours, symbols) | v27r3 (reference) |
|---|---|---|---|
| package name | `Rutabaga-26.10.10` | `GN-Turnip-Rutubaga-V27-G` | `Turnip v27.0.0-R3` |
| author field | `GameHub` | `StevenMXZ, Joshua Tam` | `StevenMXZ` |
| `driverVersion` | `26.3.0-devel-b00479181d` | `Vulkan 1.4.368` | `Vulkan 1.4.368` |
| file size | 17 927 672 B | 66 496 248 B | 8 487 576 B |
| md5 | `781061c5fbde0c349bf29726e5c77140` | `87c0c3291769495a7de30893b79af10a` | `04c423f21446a7fea19e102282fbe02c` |
| BuildID | `f2660cd1a22183b909486c5a88da298507f06a36` | `a668de88656651091143c41dc7acbb46b4d92f99` | `903dfe7873d1620904c89f68f71a2c02299499de` |
| target | Android 34, NDK r29 | Android 35, NDK r29 | Android 35, NDK r29 |
| stripped | no | **no, with debug info** | **yes** |
| defined symbols | 11 559 | 11 926 | 0 |
| dynamic symbols | 1 | 1 | 1 |

`Rutabaga-26.10.10` is GameHub's own release number (2026, month 10, build 10). It is not a Mesa
version — the only Mesa version evidence is `driverVersion`.

## Section sizes

The only honest comparison between two independently laid-out builds.

| section | rutabaga | G | v27r3 |
|---|---|---|---|
| `.text` | 4 211 112 | 4 100 376 | 4 167 488 |
| `.rodata` | 8 950 412 | 3 054 660 | 3 055 908 |
| `.data` | 10 392 | 10 360 | 10 344 |
| `.debug_info` | 724 931 | 29 939 217 | 0 |
| `.symtab` | 703 080 | 790 920 | 0 |

Two readings matter:

- **`.rodata` is not behaviour.** The 5.9 MB gap between rutabaga and the other two is libc++
  demangler and `std::__ndk1` template names — the packaging difference of an unstripped build, not
  code.
- **Code is within 2.6 %.** `.text` 4 100 376 against 4 211 112 is 0.973×. These are near-identical
  drivers with a handful of real divergences, which is why the diff in `20-differences.md` is short
  and specific.
- **G is the better RE target than rutabaga.** Rutabaga has 0.72 MB of `.debug_info` — enough to
  name a symbol, not enough for `file:line`. G has 29.9 MB of line tables covering the same
  function set, so a fault on our side can be located exactly.

**The baseline moved to H.** G was built from the patch stack at `497c9e9ef42`; the stack now lives as
seven commits on the mesa branch `port-gamehub` (`674c54fd70e`), and H is the build from it:
8 420 560 B, md5 `e908819f347e5bfb1a71a25b47626062`, BuildID
`0ce201f94c5f2889e56186c577cede11e47d507d`, `.text` 4 100 400, `.rodata` 3 054 660, `.data` 10 360.
H and F (the same stack at `497c9e9ef42`) differ by 872 `.text` bytes — the four intervening upstream
commits do not touch `src/freedreno`, so that is codegen drift. The branch replay itself is
instruction-identical to a patch-mode build at the same base; see the gate in `60-port-plan.md`.

## Source pins

| side | pin | reachable? | confidence |
|---|---|---|---|
| rutabaga | `b00479181d`, `26.3.0-devel` | **no** — `git fetch origin b00479181d` fails, `git cat-file` finds nothing | **proxy only**: tag `mesa-26.3.0` (`0a6fa60abb7`, 2026-11-09) read via `git show <rev>:path` in `/data/workspace/Projects/mesa` |
| G | `497c9e9ef42bea19889b77930016b0c2bb3b1498` | **yes**, current `origin/main` tip on build day | exact, plus the 10 applied files in `40-patches.md` |
| v27r3 | `c5ef4bdfabf2e1a76d5e41ab8e5d75ddbc121275` | yes, 2026-11-19 | base only — the binary is base + 23 files under `patches/`, tag `v40` (`4b796491db`, 2026-11-23) |

### Why "26.3.0-devel" bounds the fork date

Mesa's `VERSION` file on `main` always names the *next* release with a `-devel` suffix:

| date | commit | `main` reads |
|---|---|---|
| 2026-07-15 | `06272731414` "VERSION: bump to 26.3" | `26.3.0-devel` |
| 2026-10-15 | `a31f140e283` "VERSION: bump to 27.0" | `27.0.0-devel` |

A tree whose VERSION reads `26.3.0-devel` is therefore a `main` snapshot between those two dates —
not the 26.3 release branch, which says `26.3.0`, and nowhere near today's `main`, which says
`27.0.0-devel`. That gives the size of the gap:

```
freedreno/vulkan commits after the latest possible fork date (2026-10-15):   82
freedreno/vulkan commits after the earliest (2026-07-15):                   294
total commits in that window:                                             8 629
```

The gap is a range, not a number, and it is the honest framing for every "port the fix" idea. Ranked
by file inside the 26.3-tag window: `tu_cmd_buffer.cc` 56, `tu_device.cc` 38, `tu_knl_kgsl.cc` 22,
`tu_shader.cc` 18, `tu_pipeline.cc` 9.

`b00479181d` being unreachable from `gitlab.freedesktop.org` is itself the finding: it is a GameHub
commit that does not exist upstream, so their tree cannot be checked out, diffed or blamed.

## Rebuilding G

Three switches exist in `../build_turnip.sh`:

```sh
MESA_SYM=1                 # adds -g and passes -Dstrip=false; default 0
DRIVER_NAME=<name>         # output zip and meta.json "name"; default GN-Turnip-V27
MESA_COMMIT=<sha>          # pin upstream; unset means origin/main
```

`patches/` holds all 23 files that came with the recipe, untouched, plus `tu-suballoc-pipeline-1m.patch`.
Eleven of the 24 are applied by the script, two are support (`mesa_edit.py` is imported,
`u_gralloc_aimapper.c` is copied in), and eleven are present but deliberately not applied —
`40-patches.md` says what each of those does and why it stays out.

Three files were added here during the suballocator investigation and later deleted, along with the
`TU_SUBALLOC_PATCH` switch that drove them. The 1 MB chunk they were competing with is now the default.

```sh
cd /data/workspace/Hacking/drivers/Adreno-Tools-Drivers
MESA_COMMIT=497c9e9ef42bea19889b77930016b0c2bb3b1498 \
MESA_SYM=1 \
DRIVER_NAME=GN-Turnip-Rutubaga-V27-G \
PYTHONPATH=$PWD/turnip_workdir/pydeps \
bash build_turnip.sh
```

The zip lands at `turnip_workdir/GN-Turnip-Rutubaga-V27-G.zip`, the `.so` at
`turnip_workdir/install/lib/libvulkan_freedreno.so`. AdrenoTools needs only the `.so` plus
`meta.json`, so the 66 MB artifact installs exactly like the 8 MB one. Wall time ~110 s.

`DRIVER_NAME` is not cosmetic: the script previously hardcoded `Turnip_v27.0.0-R3`, so a self-build
was indistinguishable from the released `v40` and two variants silently overwrote each other. The
trailing `-R<n>` also sets `meta.json`'s `packageVersion`, so a build named `…-R1` cannot ship a
manifest claiming `R2`.

### The CI release

`.github/workflows/build_turnip.yml` produces **`GN-Turnip_v27.0.0-R1`** — that single `DRIVER_NAME`
env is the artifact name, the zip filename and `meta.json`'s `name`, so the release cannot be named
differently from what it ships. Two things about it are load-bearing and were both wrong before:
`MESA_COMMIT` pins the base (`674c54fd70e`, the one every measurement here was taken on) rather than
following `origin/main`, and `pyyaml` is installed although it looks optional — `meson.build` lists
`'yaml'` with `required_if: true`, so configure fails without it and no zip is ever produced.

**The artifact must have `meta.json` at its top level.** `AdrenotoolsManager.installDriver()`
(`GameNative`, `app/src/main/java/com/winlator/contents/AdrenotoolsManager.java:147`) unzips every
entry into a temp directory and then looks for `meta.json` *there*; if it is absent the install is
abandoned with "a valid driver has not been selected". Because `actions/upload-artifact` always wraps
what it is given in its own zip, uploading the built `GN-Turnip_v27.0.0-R1.zip` produced an artifact
whose only entry was that zip — one level too deep, and every download was uninstallable. The workflow
therefore uploads `turnip_workdir/install/lib/meta.json` and `libvulkan_freedreno.so` rather than the
zip, so the artifact archive *is* the driver zip. The draft-release fallback uploads the raw file as a
release asset and never had this problem.

From the migration onward, the driver comes from a **branch** rather than a patch stack:
`MESA_REPO=/data/workspace/Projects/mesa MESA_BRANCH=port-gamehub` replaces `MESA_COMMIT` and
`apply_unified_patches()` is skipped. `MESA_COMMIT` keeps working for a pinned upstream build, which
is what a bisect needs. See `60-port-plan.md`.

## Why the base is `497c9e9ef42` and not an older `main`

`497c9e9ef42` is four commits past `f71656c6cd9` and adds one Vulkan change:

> tu: Use the empty FS when linking without a fragment shader library

Before it, `tu_pipeline_builder_build` only substituted an empty FS when the app supplied the
fragment-shader subset (`builder->state & VK_GRAPHICS_PIPELINE_LIBRARY_FRAGMENT_SHADER_BIT_EXT`).
Link a complete pipeline with static rasterizer discard and no FS library — which vkd3d-proton does
for stream-output pipelines under GPL — and `shaders[MESA_SHADER_FRAGMENT]` stays NULL, then:

```c
   prog->per_view_viewport =
      !last_variant->writes_viewport &&
      (dev->vk.enabled_features.multiviewPerViewViewports ||
       (shaders[MESA_SHADER_FRAGMENT]->fs.has_fdm &&    /* NULL deref */
```

Line 4022 of the same file guards the identical expression (`!(fs && fs->fs.has_fdm)`), so the
inconsistency is real and the crash is real. It is **not** the precache failure — that one is in
`vkCreateComputePipelines`, which has no fragment shader and never enters this path — but it is a
free fix for a crash class we are exposed to, and it costs nothing to be on the newer base.
