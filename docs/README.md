# Why did rutabaga clear the shader precache when our driver did not?

Reverse-engineering study of two Turnip builds on the same device (AYN Odin 3, Adreno 830 / A8XX,
KGSL) running Phantom Blade Zero, opened because one build completed the game's bundle precache and
ours died at roughly 7X % of it. **That question is answered** — the cause was the map ceiling, not a
fault in `vkCreateComputePipelines`, and the fix is one line. The tables below are the record of the
builds as they stood at the time; `80-stage1-chunk-size.md` is the build that now runs the game.

| | driver | source | result |
|---|---|---|---|
| **works** | `Rutabaga-26.10.10` (GameHub) | Mesa `26.3.0-devel`, fork `b00479181d` — unreachable, plus two features upstream never had | finishes the precache, 52 948 frames, RSS 6 514 MB |
| **fails** | `GN-Turnip-Rutubaga-V27-G` (ours) | Mesa `497c9e9ef42` + the 10 applied files in `40-patches.md`, built with symbols | dies at 7X %, same point as every stripped build of the same stack |
| reference | `Turnip_v27.0.0-R3` (StevenMXZ, tag `v40`) | Mesa `c5ef4bdfabf2` + 23 files under `patches/` | dies at 7X %; source of the recipe, not of the fix |

## The answer so far, in one paragraph

**The driver now runs the game.** Stage 0 measured why every earlier build died: not a bad pointer in
`vkCreateComputePipelines` but the map ceiling — 9 663 of 11 174 KGSL mappings were one allocator's
128 KB chunks, holding 1 208 MiB, and not one was ever freed. Raising that chunk to 1 MB
(`ec97aaa0935`, one line) puts the same bytes in one mapping per MiB; the build clears the precache
that killed every predecessor, reaches the main menu at 60 fps and is in gameplay at 25–26 fps, still
running at 52 minutes where H died at 23. What remains is performance and the parts GameHub ported
that we do not have — a lineage gap plus `VK_KHR_copy_memory_indirect`, mesh emulation and KGSL
timelines, none of which this run has yet shown to be needed.

## Read in this order

| doc | what it answers |
|---|---|
| `10-drivers.md` | which build is which — hashes, BuildIDs, section sizes, symbols, source pins; how to rebuild G |
| `20-differences.md` | the binary-level differences, read off both ELFs: suballocator, flag handling, mesh, copies, upload path |
| `30-verdicts.md` | proven / falsified / open, one item each, with the evidence that settles it |
| `40-patches.md` | the eleven files applied, and the eleven left out of the build, with the reason for each |
| `50-vma-ceiling.md` | the map-count question — why it is real, and why rutabaga never reaches it |
| `60-port-plan.md` | the plan to beat both drivers: commits on `port-gamehub`, the memory policy neither has, and the feature ports |
| `70-stage0-measurements.md` | a full failing session of H: the trajectory, where the maps go, which allocator, and the exact death chain |
| `80-stage1-chunk-size.md` | the 1 MB chunk build: the first one that reaches gameplay |

## Layout

```
bin/rutabaga/                     Turnip-Rutabaga-v3   17.9 MB, symbols
bin/GN-Turnip-Rutubaga-V27-G/     ours, unstripped     66.5 MB, full DWARF
bin/v27r3/                        Turnip_v27.0.0-R3     8.5 MB, stripped
dis/                              symbol lists, section tables, string dumps
```

**Tracked:** the `.md` notes only. **Gitignored:** `bin/` and `dis/` — driver builds that already
exist outside this repo, plus dumps regenerated on demand. Identity records are the two tables in
`10-drivers.md`.

Restore the two vendor binaries with:

```bash
cp ../Turnip-Rutabaga-v3/libvulkan_freedreno.so      bin/rutabaga/
cp ../Turnip_v27.0.0-R3/libvulkan_freedreno.so       bin/v27r3/
md5sum bin/*/libvulkan_freedreno.so    # against 10-drivers.md
```

Our own binaries come from `../build_turnip.sh`; the command that reproduces G is in
`10-drivers.md`. No Mesa checkout is kept here: the script deletes and re-clones
`../turnip_workdir/mesa` on every run, so read patch targets from that workdir while a build is
warm, or from `git show <rev>:path` in `/data/workspace/Projects/mesa`.

## The next step, and only one

Two of stage 0's three items are answered by `70-stage0-measurements.md`; the faulting frame is not,
because H's death produced no tombstone and no address — wine caught the fault and then failed to
dispatch it. So the one thing left is to catch it earlier, with a debugger already attached, in the
same session that also counts the requested extensions:

```sh
adb push $NDK/prebuilt/android-arm64/gdbserver/gdbserver /data/local/tmp/gdbserver
adb shell run-as app.gamenative cp /data/local/tmp/gdbserver files/gdbserver
adb forward tcp:5039 tcp:5039
adb shell run-as app.gamenative ./files/gdbserver --attach :5039 <PBZ_PID>
gdb -q -ex 'set architecture aarch64' -ex 'target remote :5039' \
    -ex 'handle SIGSEGV stop print pass' -ex 'continue'
# on the stop: bt ; info registers pc ; x/8i $pc-16
```

This needs an **unstripped H**. G is unstripped but built from the previous base (`497c9e9ef42`), and
H's `.text` differs from F's by 872 bytes, so G's symbol addresses are close but not guaranteed. Build
H with `MESA_SYM=1` and the same `MESA_BRANCH`, and the addresses match the stripped H exactly —
`-g` adds no allocated sections.

An alternative that needs no session: `break vkEnumerateDeviceExtensionProperties` at startup and
count the names the title asks for. That is the only remaining way to decide whether mesh (31 KB of
code, one prior failure) is worth porting at all.

## Two rules this study produced, worth carrying elsewhere

- **A binary beats a patch list.** Three claims were asserted from upstream source and all three
  were wrong when the ELF was read: the `FORCE_32BIT` placement, the extension advertisement, and
  whether rutabaga has mesh at all. `llvm-nm` on both sides settles in one command what source
  reading cannot.
- **An extension name string is not an advertisement.** Every extension name is baked into both
  binaries by the Vulkan registry tables. Only `tu_*` entry points distinguish implemented from
  merely named.
