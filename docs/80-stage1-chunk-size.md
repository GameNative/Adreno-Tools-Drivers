# Stage 1 — 1 MB pipeline chunks, measured

`ec97aaa0935`, one line: `pipeline_suballoc` default `128 * 1024` → `1024 * 1024`
(`tu_device.cc:3118`). Nothing else changed. Build md5 `efb40614c3ab4e0ae0ce26f83979eb74`,
verified on device before the session by md5 of the file the process had mapped.

## It clears the precache

**This is the first build of ours that reaches gameplay.** H dies 23 minutes in, at 65 771 maps,
inside the shader precache. S1 ran **59 minutes** (3 516 s), produced the main menu at 60 fps, was in
gameplay at 25–26 fps, and ended **without a fault** — `gpufaults` unchanged, no scudo error, no SEH
failure, no tombstone.

```
                 H                       S1
ended           t=1401 s, 65 771 maps    t=3516 s, 51 437 maps, clean exit
reached         never (precache)         main menu, then gameplay
peak maps       65 771                   51 559 at t=3506
slope           26.8 maps/s              11.3 maps/s whole run
kgsl slope      11.2 /s                  2.60 /s whole run
```

Phase by phase, S1:

```
startup burst    t=   0- 300   maps 37.3/s   kgsl 2.02/s   15 668 -> 26 715
precache         t= 300-1600  maps 17.6/s   kgsl 1.36/s   26 759 -> 49 515
level transition t=1600-2600  maps -9.8/s   kgsl 2.12/s   49 573 -> 39 869
gameplay         t=2600-3516  maps 12.6/s   kgsl 4.11/s   39 931 -> 51 439
```

The precache that killed every earlier build finished at **49 515** instead of 65 771, and then the
guest **gave 9 700 back** across the level transition — mappings are not a one-way ratchet, which no
earlier build was alive long enough to show. The final climb is new level content, not a leak.

## The mechanism did exactly what the arithmetic said

kgsl mapping histogram, mid-gameplay:

```
  size           count   total
  1 048 576      2 059   2 059 MiB   <- the new pipeline_suballoc default
    131 072      1 369     171 MiB   <- still there, see below
     65 536      2 404     150 MiB
     16 384      1 889      30 MiB
      4 096        422       2 MiB
```

2 059 MiB in 2 059 mappings. The same bytes in 128 KB chunks would be **22 963 mappings** — a saving
of ~20 900, which is the whole distance between H's death and S1's survival. The prediction in
`50-vma-ceiling.md` was 1 208 VMAs for 1 208 MiB; the measurement is 2 059 for 2 059 MiB, i.e. one
mapping per MiB exactly. The absolute byte total grew because the session got to do more work.

## What it cost

RSS reached **10.4 GB** against H's 9.2. The container's `maxDeviceMemory=4096` does not gate this:
`VK_EXT_memory_budget` in this driver only *reports* (`vk_memory_budget_used` is read in
`tu_GetPhysicalDeviceMemoryProperties2` and nowhere in an allocation path), and `maxDeviceMemory` is
consumed by Winlator's Vortek path and DXVK's `dxgi.maxDeviceMemory`, neither of which is in use here.

Two things I stated wrongly the first time and am correcting:

**Tail waste does not scale with chunk size the way it looks.** Per chunk, a 1 MB chunk can waste up
to 255× more than a 128 KB one. Per *session* it is the opposite: chunks fill until the next
allocation does not fit, so waste per chunk is on the order of *one average allocation*, and the
chunk count is `bytes / chunk`. Total waste therefore goes as `bytes × avg_alloc / (2 × chunk)` —
bigger chunks waste **less** in absolute terms. The RSS rise is not tail waste.

**The RSS rise is retention, and it is now measured.** Two snapshots 41 minutes apart, spanning a
level transition:

```
freed    99 mappings    14.2 MiB total    sizes: 8192×62, 16384×19, 32768×6, 65536×5,
                                                 4 MiB×3, 131072×3
         of which 1 MiB chunks freed: 0
new    7 196 mappings    1.77 GiB          of which 1 236 were 1 MiB chunks = 1.2 GiB
```

**Not one pipeline chunk was ever released**, including across the level transition that gave the
guest heap 9 700 mappings back. So the 1 MB setting does not create a retention bug — the retention
was already absolute — it makes each retained chunk cost 8× the RSS. Those same bytes in 128 KB chunks
would be 9 888 mappings, i.e. the wall; in 1 MB chunks it is 1 236 mappings and 1.2 GiB.

That is the whole trade, stated honestly: **we swapped a hard cap on mappings for a soft cap on
RSS.** The leftover hazard is that 1.2 GiB per streamed level is a ratchet, and at 10.4 GB with the
device's real memory in the 12–16 GB class there are only a few more levels before the OOM killer
replaces the map-count wall. The next lever is not chunk size — it is making a retired chunk actually
die.

## The patch path reproduces it

`patches/common/tu-suballoc-pipeline-1m.patch` carries the same one line, and `build_turnip.sh`
applies it unconditionally in the default path with a `grep` assertion that it landed. Verified by
building **P1** from the patch stack at the same base `674c54fd70e` and comparing it to S1:

```
                          mov w2,#0x20000   mov w2,#0x100000
H   (patch stack, 128 KB)       3                  1
S1  (branch commit)             2                  2
P1  (patch stack, 1 MB)         2                  2        <- same as S1

P1 vs S1: identical .text size, 1 026 584 instructions each,
          and exactly one differing operand — the embedded commit sha.
```

So the two delivery paths now agree, and the default output of `build_turnip.sh` is no longer a driver
known to fail. The 256 KB variant it was compared against is gone from the tree; had it been kept it
would not have applied on top of the default anyway, since its hunk rewrites the same `128 * 1024` line
the 1 MB patch now owns.

## Still open

- **1 369 mappings of exactly 131 072 B remain.** `kgsl_profiling_suballoc` uses the same 128 KB
  default and was deliberately left alone as the second variable; it is the obvious next step, but a
  title with no performance queries enabled should not hold 171 MiB of profiling chunks, so the
  source of these needs identifying first rather than assuming.
- **kgsl slope rises through gameplay** (1.36 → 4.11 /s) as levels stream in. At 4.11/s from 8 692
  the ceiling is ~3.8 hours away — far, but finite, and it is entirely the driver now.
- **fps 25–26 in the opening scene is not yet a performance result.** There is no baseline from our
  driver in gameplay to compare against, because no build of ours ever got there. Rutabaga has one:
  measure it next, same scene, same settings. The user's report from watching both is that rutabaga
  shows **many missing artifacts** where ours renders most textures correctly — so on image quality
  we already lead, and fps is the axis still unmeasured.
