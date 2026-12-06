# DeepSeek V4.1 Flash 1017 on macOS (Apple M3) — eligible upstream PRs

Survey of [antirez/ds4](https://github.com/antirez/ds4) pull requests that either **improve performance** or **add functionality** for this target.

> Later PRs and the Qwen4-35B-A3B candidates are covered in
> [plans/round2-candidates.md](plans/round2-candidates.md), which also applies the
> staleness and superseded checks that this survey predates.

| | |
|---|---|
| Target model | DeepSeek V4.1 Flash **1017** (text + vision) |
| Target platform | Apple **M3** family, macOS, Metal backend |
| Repo snapshot | `upstream/main` = `b3f5018` (fork synced), 2026-11-29 |
| PRs scanned | **890** (558 open, 332 closed; all pages of the GitHub API) |
| Cited here | **275** (205 open, 54 closed-unmerged, 16 already merged) |
| Not done | no model download, no build, no inference, no benchmark run |

Every speed figure below is the **PR author's own claim**, not reproduced. PRs marked CLOSED were closed *without* merging and are listed because the code is still there to review or revive.

## Read this first: the memory reality on an M3

| V4.1 target | File size | Main weights | Fits on an M3 Max (128 GB)? |
|---|---:|---:|---|
| `ds41f-q2` | 341 GiB | 152 GiB | No — needs SSD streaming |
| `ds41f-q4` | 483 GiB | 294 GiB | No — needs SSD streaming |
| `ds41f-mxfp4` | 467 GiB | 278 GiB | No — needs SSD streaming |
| Q1 `UD-IQ1_S` ([#1237](https://github.com/antirez/ds4/pull/1237)) | not stated | smaller | **Yes, resident — but only with that PR** |

Per `docs/MODELS.md`: Engram tables are 189 GiB and are **always** read from disk, never resident; the GGUF must live on a fast local SSD. V4.1 pipeline parallelism is not implemented, and V4.1 vision is Metal-only.

Consequences for this survey:
1. **Tier B (streaming / Engram / mlock) is not optional** — it is the main path, not an optimisation.
2. Steady-state decode is bound by disk reads and command-buffer synchronisation, so the highest-value PRs are the ones that remove per-layer GPU waits and per-token Engram reads.
3. `--think`/`--power 100` is required on V4.1 (`README.md`), so power-throttling bugs ([#464](https://github.com/antirez/ds4/pull/464)) hit this target directly.
4. M3 is a **pre-M5** GPU: Metal 4 TensorOps PRs (#15, #1120, #947, #149, #169) are M5-only and were excluded.

## How the list was built
1. Enumerated all 890 PRs (state + `merged_at`) through the REST API.
2. Dropped PRs that touch **only** CUDA / ROCm / Strix Halo / DGX Spark / Vulkan / Windows / x86-SIMD paths, and PRs for **other models** (GLM 5.x, Qwen3.8, V4 PRO, Laguna, Kimi, MiniMax, MiMo, Flint, Kolibri, Inkling).
3. For the remaining 352 candidates, fetched the changed-file list to confirm backend (Metal vs CUDA) and to tag DS4.1-specific edits (`ds4_deepseek41_*`, indexer, Engram, `ds41` paths).
4. Re-added four PRs whose titles tripped the model filter but are on-target: #1090 (DS4.1 **and** GLM), #1263 / #1299 (V4.1 **D**Spark loader), #798 (DS4 SSD + DSpark).
5. Grouped by *what the change does to this workload*, not by author or date.

Status legend: **MERGED** = already in `main` (nothing to do), **OPEN** = reviewable now, **CLOSED** = closed unmerged. `Diff` is `+added/-deleted` lines.

## Summary by tier

| Tier | What it buys on an M3 | PRs |
|---|---|---:|
| A | Decode/prefill speed directly on the 1017 paths | 23 |
| B | Making 341 GiB usable on one Mac at sane tok/s | 20 |
| C | Generic Metal speed that V4.1 also inherits | 32 |
| D | Long context and RAM headroom | 17 |
| E | Getting 1017 loaded / fitting a smaller quant | 23 |
| F | V4.1 vision (Metal-only) | 21 |
| G | Server / OpenAI-API surface | 78 |
| H | Agent and CLI surface | 36 |
| I | Tokenizer, KV-store, speculation: real-world latency | 25 |

### DeepSeek V4.1 Flash 1017 - Metal decode/prefill performance (model-specific)

| PR | Status | Author | Diff | Title / why it is eligible here |
|---:|---|---|---:|---|
| [#1073](https://github.com/antirez/ds4/pull/1073) | MERGED | kernelpool | +9329/-699 | **Speed up DeepSeek V4.1 Flash on Metal** — MERGED. ~2.2x single-Mac decode on M3 Ultra vs main, byte-identical output; also helps 2-Mac TP. |
| [#1261](https://github.com/antirez/ds4/pull/1261) | MERGED | HDYS-TTBYS | +77/-13 | **Pipeline V4.1 single-host decode command buffers** — MERGED. Commits each of the 40 decode layers without waiting; kills the 181 µs submit gap. |
| [#1262](https://github.com/antirez/ds4/pull/1262) | MERGED | HDYS-TTBYS | +298/-14 | **Optimize V4.1 long-context decode** — MERGED. Long-context decode: top-k prefix merge, byte-identical. |
| [#1041](https://github.com/antirez/ds4/pull/1041) | OPEN | adriangalilea | +42/-8 | **v41: queue single-box decode layers and commit each without waiting (+37% decode on M3 Ultra, bit-exact)** — +37% decode M3 Ultra, bit-exact: queue single-box decode layers like the TP path. Small diff (42/-8). |
| [#1042](https://github.com/antirez/ds4/pull/1042) | OPEN | adriangalilea | +1642/-37 | **v41: fuse the single-box decode glue (HC, MoE, attention): +20% on M3 Ultra on top of #1041, bit-exact** — +20% on top of #1041: fuses HC/MoE/attention decode glue. Large diff, same author; stacks on 1041. |
| [#1043](https://github.com/antirez/ds4/pull/1043) | OPEN | adriangalilea | +5/-1 | **metal: Q4_K group-6 expert table by default for DeepSeek V4.1 Flash (+2.3% decode on M3 Ultra, greedy-identical)** — +2.3% decode, greedy-identical: default the Q4_K group-6 expert table for V4.1. 5-line change. |
| [#1067](https://github.com/antirez/ds4/pull/1067) | OPEN | notatestuser | +309/-93 | **Metal V4.1 decode: one command-buffer wait per token, Engram reads on threads** — +45% decode (26.07 vs 17.94 tok/s) on M3 Ultra 512GB: one command-buffer wait per token + threaded Engram reads. |
| [#1049](https://github.com/antirez/ds4/pull/1049) | CLOSED | adriangalilea | +54/-10 | **perf(v41): reuse gathered KV across scalar reuse layers** — Reuse gathered compressed KV across scalar Reuse layers instead of re-gathering per layer. |
| [#1060](https://github.com/antirez/ds4/pull/1060) | OPEN | gaineyllc | +510/-0 | **metal: radix-select top-k for the V4.1 indexer** — Radix-select top-k for the V4.1 indexer; targets the 435k-row selection cost at long ctx. |
| [#1061](https://github.com/antirez/ds4/pull/1061) | OPEN | gaineyllc | +283/-6 | **metal: decode-shaped V4.1 indexer kernels for long contexts** — Decode-shaped indexer kernels so 1-3 token decode stops running the prefill-shaped indexer. |
| [#1267](https://github.com/antirez/ds4/pull/1267) | OPEN | HDYS-TTBYS | +276/-5 | **Score four indexer rows per SIMD group** — Score four indexer rows per SIMD group instead of one row per threadgroup. |
| [#1285](https://github.com/antirez/ds4/pull/1285) | OPEN | HDYS-TTBYS | +564/-39 | **metal: bf16 V4.1 index cache with tensor score path** — bf16 V4.1 index cache + tensor score path. |
| [#1286](https://github.com/antirez/ds4/pull/1286) | OPEN | HDYS-TTBYS | +393/-3 | **metal: reuse q8_0 weight loads for 2-8 decode rows** — Reuse q8_0 weight rows for 2-8 decode rows (DSpark draft/verify small batches). |
| [#1290](https://github.com/antirez/ds4/pull/1290) | OPEN | HDYS-TTBYS | +920/-9 | **Metal: reuse f16 weight rows for 2-8 decode rows** — Reuse f16 weight rows for 2-8 decode rows; biggest win on Engram KV projection. |
| [#1204](https://github.com/antirez/ds4/pull/1204) | OPEN | yijunyu | +229/-11 | **Metal: fuse the V4.1 shared expert's gate, up and SwiGLU** — Fuse the V4.1 shared expert gate+up+SwiGLU on Metal (CUDA counterpart already landed). |
| [#1178](https://github.com/antirez/ds4/pull/1178) | CLOSED | williamxie1989 | +733/-113 | **v41: resolve the streaming MoE routing on a GPU-gated binding thread** — Resolve streaming MoE routing on a GPU-gated binding thread. Note: author retracted the first bit-identical claim. |
| [#959](https://github.com/antirez/ds4/pull/959) | OPEN | emilianbold | +353/-67 | **metal: prune top-k argsort merge rounds to top_k** — Prune top-k argsort merge rounds to top_k instead of the full row width. |
| [#1192](https://github.com/antirez/ds4/pull/1192) | CLOSED | emilianbold | +4/-2 | **metal: use shuffle network for non-causal top-k block sort** — Shuffle network for the non-causal top-k block sort (was threadgroup bitonic). |
| [#1090](https://github.com/antirez/ds4/pull/1090) | OPEN | trueimage | +216873/-530 | **metal: accelerate bit-exact DeepSeek V4.1 and GLM 5.3 Flash on M3 Ultra** — Six commits, bit-exact, M3 Ultra: queued decode, overlapping Engram reads, attention/projection fusions. 216k-line diff - review cost is the risk. |
| [#952](https://github.com/antirez/ds4/pull/952) | OPEN | GiorgioOppo | +72775/-1825 | **AProjQ4: imatrix-guided Q4_K attention and GPU runtime optimizations** — AProjQ4: imatrix-guided Q4_K attention + GPU runtime opts, with Metal Q4/Q8 numbers. 72k-line diff. |
| [#1298](https://github.com/antirez/ds4/pull/1298) | OPEN | amittell | +72/-3 | **Add opt-in V4.1 decode timing breakdown (DS4_V41_STEP_TIMING, DS4_V41_LAYER_TIMING)** — Opt-in V4.1 decode timing breakdown (DS4_V41_STEP_TIMING / _LAYER_TIMING) - measurement, not speed. |
| [#1234](https://github.com/antirez/ds4/pull/1234) | CLOSED | nomishbhardwaj | +4/-2 | **metal: use exact divisions in the V4.1 FP4 activation quantizer** — Exact divisions in the V4.1 FP4 activation quantizer; fixes test-deepseek41-metal on M5 Max. |
| [#1272](https://github.com/antirez/ds4/pull/1272) | OPEN | HDYS-TTBYS | +143/-6 | **Prefill: make the V4.1 decoder suffix bit-identical to full prefill** — Make the V4.1 decoder suffix bit-identical to full prefill (needed before trusting prefix-reuse wins). |

### SSD streaming, Engram and memory residency (mandatory: V4.1 Q2 is 341 GiB, M3 caps at 128 GB)

| PR | Status | Author | Diff | Title / why it is eligible here |
|---:|---|---|---:|---|
| [#1034](https://github.com/antirez/ds4/pull/1034) | MERGED | Dango233 | +322/-5 | **metal: reduce decode synchronization for DeepSeek V4.1 Flash SSD streaming** — MERGED. Fewer per-layer waits in V4.1 single-host SSD decode (opt-in env switch). |
| [#1033](https://github.com/antirez/ds4/pull/1033) | OPEN | Dango233 | +822/-0 | **metal: add opt-in slab residency for DeepSeek V4.1 Flash （M2 192GB 0.25tk/s -> 13tk/s)** — Opt-in slab residency: M2 Ultra 192GB went 0.25 -> 13 tok/s by fixing multi-second submits. macOS 15+. |
| [#1035](https://github.com/antirez/ds4/pull/1035) | CLOSED | Dango233 | +380/-0 | **engram: parallelize DeepSeek V4.1 Flash decode reads on macOS** — Parallelize macOS single-token Engram reads into four joined readers (off by default). |
| [#1072](https://github.com/antirez/ds4/pull/1072) | CLOSED | jjakemaness | +8/-2 | **Let V4.1 single-token decode use the concurrent Engram reader** — Let V4.1 single-token decode use the existing concurrent Engram reader (8-line change). |
| [#1247](https://github.com/antirez/ds4/pull/1247) | OPEN | audreyt | +26/-9 | **Fix Engram unmapping on larger host pages** — Fix Engram unmapping when host pages are larger than the GGUF alignment. |
| [#1236](https://github.com/antirez/ds4/pull/1236) | CLOSED | nomishbhardwaj | +19/-5 | **metal: process medium V4.1 SSD appends in one layer sweep** — Process medium V4.1 SSD appends (2048<N<8192) in one layer sweep. |
| [#1321](https://github.com/antirez/ds4/pull/1321) | OPEN | emilianbold | +1946/-2 | **DeepSeek V4.1: seed the SSD expert cache from a routing hotlist** — Seed the SSD expert cache from a routing hotlist so first decode turns stop missing cold. |
| [#1125](https://github.com/antirez/ds4/pull/1125) | OPEN | aamargulies | +179/-47 | **Metal: fix SSD-streaming expert cache slot leaks, in-flight recycling and prune hang** — Fix SSD-streaming expert cache slot leaks, in-flight recycling and a prune hang. |
| [#570](https://github.com/antirez/ds4/pull/570) | OPEN | jasontitus | +76/-0 | **metal: pread pool dispatch stats and IO-tier pinning for streaming experts** — pread pool dispatch stats + IO-tier pinning for streaming experts. |
| [#848](https://github.com/antirez/ds4/pull/848) | OPEN | lukeckprobierts | +724/-43 | **ssd streaming: packed expert file, +10.7% on DeepSeek V4 Flash (output byte identical)** — Packed expert file (+10.7% on V4 Flash, byte-identical) - same layout idea applies to V4.1. |
| [#849](https://github.com/antirez/ds4/pull/849) | OPEN | lukeckprobierts | +798/-10 | **ssd streaming: router-lookahead expert prefetch, +5.2% on top of #848 (output byte identical)** — Router-lookahead expert prefetch (+5.2% on top of #848); stacks on 848. |
| [#499](https://github.com/antirez/ds4/pull/499) | OPEN | hi-pauls | +64/-0 | **Opt-in mlock of non-routed weights for SSD streaming (DS4_MLOCK_NONROUTED)** — DS4_MLOCK_NONROUTED: mlock non-routed weights while routed experts stay streamed. |
| [#578](https://github.com/antirez/ds4/pull/578) | MERGED | gilbert-barajas | +382/-1 | **metal: restore streamed-expert mlock pinning (fixes #532)** — MERGED. Restore streamed-expert mlock pinning (fixes #532). |
| [#454](https://github.com/antirez/ds4/pull/454) | CLOSED | andreaborio | +23/-10 | **Metal: keep selected-address SSD prefill opt-in by default** — Keep selected-address SSD prefill opt-in by default (avoids surprise regressions). |
| [#514](https://github.com/antirez/ds4/pull/514) | CLOSED | GiorgioOppo | +7511/-544 | **Add sidecar for speed up ssd streaming** — Sidecar process to speed up SSD streaming. |
| [#637](https://github.com/antirez/ds4/pull/637) | OPEN | FabioMalpezzi | +147/-0 | **ssd-streaming: opt-in measure mode — per-token page invalidation + true disk-read accounting (Darwin)** — Darwin-only measure mode: per-token page invalidation + real disk-read accounting. Makes streaming benchmarks honest. |
| [#725](https://github.com/antirez/ds4/pull/725) | OPEN | bestbug456 | +22/-0 | **ssd: enforce streaming cache floor at one-prefill minimum** — Enforce the streaming cache floor at one prefill minimum (clearer failure instead of silent thrash). |
| [#73](https://github.com/antirez/ds4/pull/73) | OPEN | HomeroRR | +1072/-89 | **fix(ds4): Implement MoE low-memory streaming to work around macOS's kernel bug.** — MoE low-memory streaming workaround for a macOS kernel bug. |
| [#464](https://github.com/antirez/ds4/pull/464) | OPEN | omnomburp | +38/-5 | **Fix slow decodes "poisoning" sleep times when using power throttling** — Fix decode collapse under --power throttling (0.11 tok/s). V4.1 requires --power 100, so this matters. |
| [#508](https://github.com/antirez/ds4/pull/508) | OPEN | Tatlatat | +699/-15 | **CPU backend: SSD streaming for routed experts (safe CPU inference on macOS)** — CPU backend SSD streaming for routed experts on macOS (fallback when Metal path is unusable). |

### Metal backend performance that also speeds up V4.1 (pre-M5 / M3-class and general)

| PR | Status | Author | Diff | Title / why it is eligible here |
|---:|---|---|---:|---|
| [#755](https://github.com/antirez/ds4/pull/755) | MERGED | ivanfioravanti | +12818/-615 | **Decode optimizations pre-M5 and M5 kernels Q2 and mxfp4 focus** — MERGED. Decode optimizations pre-M5 + M5 kernels, Q2 and MXFP4 focus. |
| [#954](https://github.com/antirez/ds4/pull/954) | CLOSED | ivanfioravanti | +7633/-195 | **metal: pre-M5 optimizations — +3.65% MXFP4 prefill on M3 Ultra** — Pre-M5 (M1-M4) optimizations: +3.65% MXFP4 prefill on M3 Ultra, bit-identical, rollback env switches. Closed unmerged. |
| [#874](https://github.com/antirez/ds4/pull/874) | OPEN | trueimage | +678/-141 | **Tune the Metal backend for M3 Ultra** — Eleven commits tuned for M3 Ultra: +2.38% decode, prefill flat, all bit-exactness verified; includes useful negative results. |
| [#770](https://github.com/antirez/ds4/pull/770) | OPEN | kk1987 | +19/-16 | **metal: gate the M3-class fusion whitelists on the pre-M5 predicate** — Gate the M3-class fusion whitelists on the pre-M5 predicate: 15 fusions were silently skipped on M1/M2/M4. |
| [#902](https://github.com/antirez/ds4/pull/902) | OPEN | shadowkun | +1724/-51 | **M2 Ultra benchmark + whitelist it for two pre-M5 fusion paths** — Whitelist M2 Ultra for two pre-M5 fusion paths (+ benchmark data). |
| [#1127](https://github.com/antirez/ds4/pull/1127) | MERGED | emilianbold | +62/-15 | **Speed up callback-driven Metal prefill with layer overlap** — MERGED. Layer overlap for callback-driven Metal prefill. |
| [#1150](https://github.com/antirez/ds4/pull/1150) | OPEN | Cuteshy | +302/-15 | **Metal: defer hyper-connection residual writes into the next stream norm** — Defer hyper-connection residual writes into the next stream norm (per-layer pass removed). |
| [#1124](https://github.com/antirez/ds4/pull/1124) | OPEN | emilianbold | +187/-11 | **Metal: parallelize fused FP8 KV max reduction** — Parallelize the fused FP8 KV max reduction (seven 64-value chunks were serial). |
| [#1123](https://github.com/antirez/ds4/pull/1123) | OPEN | aamargulies | +44/-17 | **Metal: fix chunked-prefill SWA ring overflow and four latent kernel bugs** — Fix chunked-prefill SWA ring overflow + four latent kernel bugs. |
| [#799](https://github.com/antirez/ds4/pull/799) | OPEN | sethconvex | +769/-581 | **Metal: per-stream command-queue overlap for batched session decode (~1.7x measured)** — Per-stream command-queue overlap for batched session decode (~1.7x). |
| [#830](https://github.com/antirez/ds4/pull/830) | OPEN | adriangalilea | +213/-4 | **metal: wide-tile indexer prefill scorer over half-packed Q/K (bit-exact, +4.7% prefill at 64k)** — Wide-tile indexer prefill scorer over half-packed Q/K: bit-exact, +4.7% prefill at 64k. Base of the 830->831->832 stack. |
| [#831](https://github.com/antirez/ds4/pull/831) | OPEN | adriangalilea | +859/-6 | **metal: register-blocked, K-register-resident indexer prefill scorer (tiled4+tiled5)** — Register-blocked, K-register-resident indexer prefill scorer (tiled4+tiled5). Stacks on 830. |
| [#832](https://github.com/antirez/ds4/pull/832) | OPEN | adriangalilea | +1170/-18 | **metal: canonical top-k order + exact streaming top-512 selector** — Canonical top-k order + exact streaming top-512 selector. Stacks on 830/831. |
| [#850](https://github.com/antirez/ds4/pull/850) | OPEN | kqb | +177/-1 | **metal: scale default prefill chunk with prompt length** — Scale the default prefill chunk with prompt length instead of a fixed 4096. |
| [#864](https://github.com/antirez/ds4/pull/864) | OPEN | mobailabs | +345/-49 | **metal: speed up IQ2_XXS MoE prefill with half LUT and split MPP** — IQ2_XXS MoE prefill: baked half LUT + split MPP dequant. |
| [#399](https://github.com/antirez/ds4/pull/399) | OPEN | rwl4 | +95/-3 | **Add multi-column attn-out low projection kernel for small batches** — Multi-column attn-out low projection kernel for small batches (stops re-reading out_a per token). |
| [#306](https://github.com/antirez/ds4/pull/306) | CLOSED | hexxyan | +802/-4 | **metal: simdgroup MMA mini-GEMM for decode MoE [experimental]** — simdgroup MMA mini-GEMM for decode MoE (experimental). |
| [#559](https://github.com/antirez/ds4/pull/559) | CLOSED | EdoardoBotta | +248/-2 | **Add opt-in fused Q2 down-sum kernel** — Opt-in fused Q2 down-sum kernel. |
| [#264](https://github.com/antirez/ds4/pull/264) | MERGED | beamivalice | +112/-18 | **Add wide-token MoE prefill tiles (n64/n128 mul_mm_id)** — MERGED. Wide-token MoE prefill tiles (n64/n128 mul_mm_id). |
| [#267](https://github.com/antirez/ds4/pull/267) | CLOSED | harrychin | +5/-1 | **Keep wide MoE tiles opt-in** — Keep wide MoE tiles opt-in (follow-up guard to 264). |
| [#777](https://github.com/antirez/ds4/pull/777) | OPEN | polymorf | +7/-1 | **metal: fix staged B-tile tensor extents in the mm_id mpp kernel** — Fix staged B-tile tensor extents in the mm_id mpp kernel. |
| [#274](https://github.com/antirez/ds4/pull/274) | CLOSED | kilork | +132/-1 | **Add DS4_EMBED_KERNELS flag to embed Metal kernel sources into binary** — DS4_EMBED_KERNELS: embed Metal kernel sources in the binary (startup/packaging). |
| [#1324](https://github.com/antirez/ds4/pull/1324) | OPEN | koxudaxi | +20/-2 | **metal: select the shader language version explicitly** — Select the shader language version explicitly instead of inheriting the SDK default. |
| [#92](https://github.com/antirez/ds4/pull/92) | OPEN | ppkuchta | +8/-0 | **Fix Metal startup when default device is unavailable** — Fix Metal startup when the default device is unavailable. |
| [#575](https://github.com/antirez/ds4/pull/575) | OPEN | rinaldofesta | +17/-0 | **Resolve Metal shader sources relative to the executable** — Resolve Metal shader sources relative to the executable. |
| [#1037](https://github.com/antirez/ds4/pull/1037) | CLOSED | IngeniousIdiocy | +1/-1 | **Fix missing Metal object header dependencies** — Fix missing Metal object header dependencies (build race). |
| [#286](https://github.com/antirez/ds4/pull/286) | CLOSED | giovanni72 | +112/-0 | **metal: implement ds4_gpu_argmax_tensor (fix Metal build break)** — Implement ds4_gpu_argmax_tensor - fixes a Metal build break. |
| [#1244](https://github.com/antirez/ds4/pull/1244) | CLOSED | IngeniousIdiocy | +9/-3 | **metal: fix session memory leak on /ctx** — Fix session memory leak on /ctx. |
| [#1126](https://github.com/antirez/ds4/pull/1126) | OPEN | aamargulies | +16/-3 | **Metal: resolve keep-alive pipeline before starting keep-alive threads** — Resolve the keep-alive pipeline before starting keep-alive threads (startup race). |
| [#1347](https://github.com/antirez/ds4/pull/1347) | OPEN | maciekd | +6/-3 | **Run the Metal queue keepalive every 250 ms** — Run the Metal queue keepalive every 250 ms instead of 1 s (driver drops idle GPU mappings). |
| [#1135](https://github.com/antirez/ds4/pull/1135) | MERGED | CerebralCoding | +152/-12 | **Fix future-token leakage in Metal batched compressed attention** — MERGED. Fix future-token leakage in Metal batched compressed attention (quality). |
| [#1044](https://github.com/antirez/ds4/pull/1044) | CLOSED | emilianbold | +18/-10 | **Improve Metal router softplus accuracy for small logits** — Bit-accurate log1p series for the router softplus on small logits. |

### KV cache, long context and memory footprint

| PR | Status | Author | Diff | Title / why it is eligible here |
|---:|---|---|---:|---|
| [#1279](https://github.com/antirez/ds4/pull/1279) | OPEN | gaineyllc | +132/-19 | **V4.1: store compressed KV rows as fp16 (bit-identical, half the memory)** — Store V4.1 compressed KV rows as fp16: bit-identical, half the memory. |
| [#1282](https://github.com/antirez/ds4/pull/1282) | OPEN | gaineyllc | +675/-28 | **V4.1: pack compressed KV rows to 4 bits (bit-exact, a quarter of fp16)** — Pack compressed KV rows to 4 bits: bit-exact, a quarter of fp16. Stacks on 1279. |
| [#1010](https://github.com/antirez/ds4/pull/1010) | OPEN | evintunador | +364/-12 | **kv-cache: lazy-grow compressed KV caches instead of full-ctx up front** — Lazy-grow compressed KV caches instead of allocating full-ctx up front. |
| [#243](https://github.com/antirez/ds4/pull/243) | OPEN | TheTom | +9046/-283 | **Add opt-in KV cache compression (turbo3 / turbo4 / comp_cache + HISA indexer)** — Opt-in KV compression (turbo3/turbo4 + HISA indexer). |
| [#258](https://github.com/antirez/ds4/pull/258) | OPEN | TheTom | +491/-3 | **Add HISA hierarchical indexer for long-context decode** — HISA hierarchical indexer for long-context decode. Base of 243. |
| [#265](https://github.com/antirez/ds4/pull/265) | OPEN | hexxyan | +2063/-132 | **RFC: Planar3 KV-cache quantization for compressed attention (experimental)** — Planar3 KV-cache quantization for compressed attention (RFC). |
| [#416](https://github.com/antirez/ds4/pull/416) | CLOSED | lixiangnlp | +1567/-175 | **Metal: FP8-packed compressed-KV cache + long-context memory optimizations** — FP8-packed compressed-KV cache + long-context memory optimizations. |
| [#418](https://github.com/antirez/ds4/pull/418) | OPEN | aledesogusbusiness-hue | +1435/-175 | **Metal: FP8-packed compressed-KV cache + long-context memory optimizations** — Same as 416, still open (416 was closed). |
| [#124](https://github.com/antirez/ds4/pull/124) | CLOSED | Chedrian07 | +3583/-127 | **[codex] Add Metal TurboQuant KV cache** — Metal TurboQuant KV cache. |
| [#186](https://github.com/antirez/ds4/pull/186) | OPEN | jasontitus | +8962/-90 | **Compressed KV disk cache via streaming LZ4** — LZ4-compressed disk KV cache: 2.0-2.9x smaller checkpoints for V4/V4.1. |
| [#292](https://github.com/antirez/ds4/pull/292) | CLOSED | nullgate | +1729/-13 | **basic implementation of checkpoint based kv-cache** — Checkpoint-based KV cache. |
| [#327](https://github.com/antirez/ds4/pull/327) | OPEN | nullgate | +1719/-13 | **checkpoint cache support with optional tail-cache** — Checkpoint cache with optional tail-cache. |
| [#767](https://github.com/antirez/ds4/pull/767) | OPEN | kmike | +607/-31 | **kv-cache: serialize only occupied compressor rows in checkpoints** — Serialize only occupied compressor rows in checkpoints. |
| [#1216](https://github.com/antirez/ds4/pull/1216) | OPEN | emilianbold | +59/-21 | **kvstore: find the longest text-prefix checkpoint in one pass** — Find the longest text-prefix checkpoint in one pass instead of re-hashing per entry. |
| [#507](https://github.com/antirez/ds4/pull/507) | CLOSED | canapaio | +64/-1 | **feat(kv-cache): implement radix tree for fast prefix matching** — Radix tree for fast prefix matching in the KV cache. |
| [#942](https://github.com/antirez/ds4/pull/942) | OPEN | riccardomenegazzo | +221/-23 | **Detach tokenizer storage from model mmap** — Detach tokenizer storage from the model mmap (frees address space/pages). |
| [#883](https://github.com/antirez/ds4/pull/883) | OPEN | tedin7 | +14/-2 | **engine: clearer refusal when --ssd-streaming meets a single-GPU --gpu-vram budget (#880)** — Clearer refusal when --ssd-streaming meets a single-GPU --gpu-vram budget. |

### Loading, quantization and download support (how to fit 1017 on an M3)

| PR | Status | Author | Diff | Title / why it is eligible here |
|---:|---|---|---:|---|
| [#1237](https://github.com/antirez/ds4/pull/1237) | OPEN | audreyt | +3724/-36 | **Run DeepSeek V4.1 Flash 1017 Q1 (Unsloth UD-IQ1_S) resident on a 128 GB Mac** — Q1 (Unsloth UD-IQ1_S) routed experts: run 1017 fully resident on one 128 GiB Mac, plus a ds41f-q1 build target. |
| [#1293](https://github.com/antirez/ds4/pull/1293) | OPEN | jomplox | +3714/-118 | **Add experimental native V4.1 weights for Metal SSD inference** — Experimental native V4.1 weights (incl. 1017) for Metal SSD inference. |
| [#1225](https://github.com/antirez/ds4/pull/1225) | OPEN | nazeshinjite | +37/-14 | **Support DeepSeek V4.1 Flash 1017 by matching the vision GGUF to its language model** — Match the vision GGUF to the 1017 language checkpoint (1017 is a different revision). |
| [#1273](https://github.com/antirez/ds4/pull/1273) | OPEN | gaineyllc | +39/-8 | **v4.1 vision: require the sidecar to match the language checkpoint's revision** — Require the vision sidecar to match the language checkpoint revision. |
| [#1242](https://github.com/antirez/ds4/pull/1242) | OPEN | pminervini | +3/-3 | **Fix DeepSeek V4.1 Q2 download checksum** — Fix the DeepSeek V4.1 Q2 download checksum. |
| [#1232](https://github.com/antirez/ds4/pull/1232) | CLOSED | nomishbhardwaj | +3/-3 | **download_model: accept the 1017 ds41f-q2 file** — download_model: accept the 1017 ds41f-q2 file. |
| [#1299](https://github.com/antirez/ds4/pull/1299) | OPEN | amittell | +251/-3 | **Accept published V4.1 DSpark metadata and Markov tensor names** — Accept published V4.1 DSpark metadata and mtp.2.markov_head.* tensor names (loader compat for 1017). |
| [#1263](https://github.com/antirez/ds4/pull/1263) | OPEN | HDYS-TTBYS | +16/-0 | **Pair V4.1 DSpark support files with the language checkpoint** — Pair DSpark support files with the language checkpoint so mismatched drafters are rejected. |
| [#798](https://github.com/antirez/ds4/pull/798) | OPEN | PhilipJohnBasile | +3937/-85 | **fix DeepSeek SSD and DSpark integration** — Make DeepSeek SSD streaming and explicit DSpark coexist without silent target-only/legacy-MTP fallback; adds Metal readiness + memory admission. |
| [#1291](https://github.com/antirez/ds4/pull/1291) | OPEN | yijunyu | +2516/-0 | **Add IQ1_M as a routed-expert tensor type** — Add IQ1_M as a routed-expert tensor type. |
| [#72](https://github.com/antirez/ds4/pull/72) | OPEN | adis-b | +957/-46 | **Sub 2bit iq1s down** — Sub-2-bit IQ1_S for the down matrix. |
| [#218](https://github.com/antirez/ds4/pull/218) | CLOSED | cchuter | +1478/-52 | **Add Q8 routed expert GGUF support** — Q8 routed-expert GGUF support. |
| [#60](https://github.com/antirez/ds4/pull/60) | CLOSED | audreyt | +674/-309 | **feat(loader): support stock-recipe (Q8_0/F32) abliterated GGUFs end-to-end on Metal** — Stock-recipe (Q8_0/F32) abliterated GGUFs end-to-end on Metal. |
| [#58](https://github.com/antirez/ds4/pull/58) | CLOSED | Dango233 | +129/-21 | **fix(metal): infer model view overlap from tensors to support q4 on 192GB Macs** — Infer model view overlap from tensors - fixes Q4 on 192 GB Macs. |
| [#281](https://github.com/antirez/ds4/pull/281) | OPEN | ljubomirj | +42970/-114 | **feat: add REAP-compact GGUF support** — REAP-compact GGUF support (smaller expert sets). |
| [#1095](https://github.com/antirez/ds4/pull/1095) | OPEN | namespaceMarcello | +24/-3 | **Fix the GGUF block sizes of q8_1, iq1_s and iq4_nl** — Fix GGUF block sizes for q8_1, iq1_s and iq4_nl. |
| [#1156](https://github.com/antirez/ds4/pull/1156) | OPEN | paperniuk | +52/-2 | **Fix the iq1_s and iq4_nl block sizes in the GGUF type table** — Same block-size fix, alternative PR. |
| [#957](https://github.com/antirez/ds4/pull/957) | OPEN | paride-cmd | +119/-13 | **fix(metal): coalesce adjacent --layers model map spans** — Coalesce adjacent --layers model map spans. |
| [#1230](https://github.com/antirez/ds4/pull/1230) | OPEN | audreyt | +38/-10 | **Avoid nearest_int overflow after a collapsed weighted quant fit** — Avoid nearest_int overflow after a collapsed weighted quant fit. |
| [#741](https://github.com/antirez/ds4/pull/741) | OPEN | exochard | +13/-0 | **quantizer: reject non-finite source tensors** — Quantizer: reject non-finite source tensors. |
| [#1121](https://github.com/antirez/ds4/pull/1121) | OPEN | liuliu | +1387/-118 | **[Draft] Add resumable imatrix collection with isolated V4.1 prompt packing** — Resumable imatrix collection with isolated V4.1 prompt packing. |
| [#662](https://github.com/antirez/ds4/pull/662) | OPEN | nexus-cw | +403/-35 | **Community GGUF dialect compat for ds4f-mxfp4: metadata derivation and tensor-name aliases** — Community GGUF dialect compat: metadata derivation and tensor-name aliases (ds4f-mxfp4). |
| [#664](https://github.com/antirez/ds4/pull/664) | OPEN | nexus-cw | +799/-36 | **Community GGUF dialect compat for ds4f-mxfp4: dense BF16/F32/Q6_K load-time conversion** — Community GGUF dialect compat: dense BF16/F32/Q6_K load-time conversion. |

### Vision (V4.1 vision is Metal-only)

| PR | Status | Author | Diff | Title / why it is eligible here |
|---:|---|---|---:|---|
| [#1274](https://github.com/antirez/ds4/pull/1274) | OPEN | gaineyllc | +297/-1 | **vision: tiled flash attention for the DeepSeek ViT encoder** — Tiled flash attention for the DeepSeek ViT encoder (stops re-reading every K/V per row/head). |
| [#1276](https://github.com/antirez/ds4/pull/1276) | OPEN | gaineyllc | +406/-20 | **vision: dynamic image token budgets for DeepSeek V4.1** — Dynamic image token budgets instead of the 1024-token cap. |
| [#1278](https://github.com/antirez/ds4/pull/1278) | OPEN | gaineyllc | +1645/-39 | **server: persistent vision embedding cache; tools: batch vision client** — Persistent vision embedding cache + batched vision client. |
| [#937](https://github.com/antirez/ds4/pull/937) | OPEN | cropduster | +133/-14 | **Fix DeepSeek Vision-Exp image inference with SSD streaming on Metal** — Fix Vision-Exp image inference with SSD streaming on Metal (HTTP 400 failure mode). |
| [#1269](https://github.com/antirez/ds4/pull/1269) | OPEN | Elvis-Luo | +71/-0 | **metal: preserve image embeddings during short streaming prefill** — Preserve image embeddings during short streaming prefill. |
| [#1283](https://github.com/antirez/ds4/pull/1283) | OPEN | gaineyllc | +1048/-29 | **v4.1: rewind sessions with images in the kept prefix** — Rewind sessions that have images in the kept prefix. Stacks on 1089. |
| [#1322](https://github.com/antirez/ds4/pull/1322) | OPEN | maciekd | +101/-6 | **server: let a request with an image use the disk KV cache** — Let a request with an image use the disk KV cache. |
| [#1343](https://github.com/antirez/ds4/pull/1343) | OPEN | fitchmultz | +1080/-63 | **Save image conversations in the disk KV cache** — Save image conversations in the disk KV cache. |
| [#1344](https://github.com/antirez/ds4/pull/1344) | OPEN | fitchmultz | +86/-17 | **Keep the images of a conversation in the embedding cache** — Keep conversation images in the embedding cache. |
| [#1348](https://github.com/antirez/ds4/pull/1348) | OPEN | giuliowaitforitdavide | +3163/-13 | **feat(image): decode WebP images** — Decode WebP images. |
| [#1197](https://github.com/antirez/ds4/pull/1197) | OPEN | joohooo | +128/-2 | **Accept WebP images on macOS via ImageIO** — WebP via macOS ImageIO. |
| [#1245](https://github.com/antirez/ds4/pull/1245) | MERGED | ivanfioravanti | +10/-6 | **Allow up to 256 images per server request** — Allow up to 256 images per server request. |
| [#940](https://github.com/antirez/ds4/pull/940) | OPEN | apetersson | +13/-6 | **server: advertise loaded vision input capability** — Advertise loaded vision input capability. |
| [#1008](https://github.com/antirez/ds4/pull/1008) | OPEN | namespaceMarcello | +134/-32 | **Precompute the vision resize tap weights** — Precompute vision resize tap weights. |
| [#1013](https://github.com/antirez/ds4/pull/1013) | OPEN | namespaceMarcello | +185/-42 | **Filter vision images in two separable passes** — Filter vision images in two separable passes. |
| [#981](https://github.com/antirez/ds4/pull/981) | CLOSED | korale77 | +147/-14 | **Fix progressive JPEG AC refinement ZRL handling in Iris decoder** — Progressive JPEG AC refinement ZRL handling. |
| [#1110](https://github.com/antirez/ds4/pull/1110) | OPEN | namespaceMarcello | +69/-9 | **Decode single-component JPEG scans in raster order** — Decode single-component JPEG scans in raster order. |
| [#1112](https://github.com/antirez/ds4/pull/1112) | OPEN | namespaceMarcello | +43/-8 | **Upsample a subsampled JPEG luma plane instead of reading past it** — Upsample a subsampled JPEG luma plane instead of reading past it. |
| [#1113](https://github.com/antirez/ds4/pull/1113) | OPEN | namespaceMarcello | +58/-0 | **Reject progressive JPEG scans whose band ends past coefficient 63** — Reject progressive JPEG scans whose band ends past coefficient 63. |
| [#1303](https://github.com/antirez/ds4/pull/1303) | CLOSED | giuliowaitforitdavide | +58/-0 | **fix(jpeg): validate SOS spectral parameters in progressive scans** — Validate SOS spectral parameters in progressive scans. |
| [#1357](https://github.com/antirez/ds4/pull/1357) | OPEN | giuliowaitforitdavide | +175/-29 | **fix: reject corrupt JPEG Huffman data, bound coefficient math and fix two data races** — Reject corrupt JPEG Huffman data, bound coefficient math, fix two data races. |

### Server / API functionality (works with V4.1 on Metal)

| PR | Status | Author | Diff | Title / why it is eligible here |
|---:|---|---|---:|---|
| [#230](https://github.com/antirez/ds4/pull/230) | OPEN | Chida82 | +719/-5 | **Continuous batching** — Continuous batching. |
| [#604](https://github.com/antirez/ds4/pull/604) | OPEN | iCreil | +3526/-11 | **Server: fused single-GPU decode for --batched-session (co-decode 2-4 sessions in one graph pass)** — Fused single-GPU decode for --batched-session (co-decode 2-4 sessions in one graph pass). |
| [#601](https://github.com/antirez/ds4/pull/601) | OPEN | krunkosaurus | +143/-6 | **Fix batched prefill decode starvation** — Fix batched prefill decode starvation. |
| [#81](https://github.com/antirez/ds4/pull/81) | OPEN | easel | +376/-20 | **Add /props introspection endpoint and model meta block** — /props introspection endpoint + model meta block. |
| [#326](https://github.com/antirez/ds4/pull/326) | OPEN | shagghiesuperstar | +151/-0 | **Add read-only introspection endpoints: /health, /info, /config** — Read-only /health, /info, /config endpoints. |
| [#374](https://github.com/antirez/ds4/pull/374) | CLOSED | mcmalayalam | +12/-0 | **ds4_server: Add /health endpoint that returns HTTP 200 once model is fully loaded** — /health returning 200 once the model is fully loaded. |
| [#90](https://github.com/antirez/ds4/pull/90) | OPEN | audreyt | +21/-2 | **feat(server): add /v1/messages/count_tokens endpoint** — /v1/messages/count_tokens (Anthropic-style). |
| [#630](https://github.com/antirez/ds4/pull/630) | OPEN | iLoveBug | +161/-1 | **Add Anthropic count_tokens endpoint** — Anthropic count_tokens endpoint, alternative PR. |
| [#91](https://github.com/antirez/ds4/pull/91) | MERGED | audreyt | +1835/-192 | **feat(server): add /v1/responses (OpenAI Responses API) for Codex CLI** — /v1/responses (OpenAI Responses API) for Codex CLI. |
| [#61](https://github.com/antirez/ds4/pull/61) | OPEN | Dango233 | +70/-10 | **feat(server): support llama.cpp-style raw completions** — llama.cpp-style raw completions. |
| [#572](https://github.com/antirez/ds4/pull/572) | OPEN | Mike014 | +133/-19 | **server: add timings block to OpenAI-compatible responses (#342)** — Timings block in OpenAI-compatible responses. |
| [#1203](https://github.com/antirez/ds4/pull/1203) | OPEN | williamxie1989 | +930/-9 | **server: live prefill/decode status via GET /v1/status + macOS menu bar** — GET /v1/status live prefill/decode status + macOS menu bar. |
| [#1086](https://github.com/antirez/ds4/pull/1086) | OPEN | jyatesdotdev | +630/-11 | **server: in-process Prometheus metrics via GET /metrics** — In-process Prometheus metrics via GET /metrics. |
| [#857](https://github.com/antirez/ds4/pull/857) | CLOSED | jyatesdotdev | +379/-0 | **server: native Prometheus GET /metrics endpoint** — Native Prometheus GET /metrics endpoint (earlier attempt). |
| [#67](https://github.com/antirez/ds4/pull/67) | CLOSED | skyfallsin | +2830/-66 | **feat: multi-session pool with zero-wait switching between agents and context windows** — Multi-session pool with zero-wait switching. |
| [#66](https://github.com/antirez/ds4/pull/66) | CLOSED | unsaltedbutter-ai | +180/-3 | **feat(server): cache system prompt as a reusable KV prefix** — Cache the system prompt as a reusable KV prefix. |
| [#151](https://github.com/antirez/ds4/pull/151) | CLOSED | unsaltedbutter-ai | +71/-3 | **feat(server): optional SSE keepalive during long prefills** — SSE keepalive during long prefills. |
| [#194](https://github.com/antirez/ds4/pull/194) | CLOSED | Allen091080 | +42/-1 | **ds4-server: keep SSE connection alive during long prefill** — Keep the SSE connection alive during long prefill. |
| [#238](https://github.com/antirez/ds4/pull/238) | CLOSED | Allen091080 | +134/-0 | **ds4-server: watchdog thread + decode-loop SSE keepalive** — Watchdog thread + decode-loop SSE keepalive. |
| [#245](https://github.com/antirez/ds4/pull/245) | OPEN | Allen091080 | +26/-0 | **ds4-server: SSE keepalive during decode** — SSE keepalive during decode. |
| [#224](https://github.com/antirez/ds4/pull/224) | OPEN | njbrake | +196/-16 | ** Decouple SSE prefill keepalive from progress callback** — Decouple SSE prefill keepalive from the progress callback. |
| [#227](https://github.com/antirez/ds4/pull/227) | OPEN | ridhinva | +72/-0 | **Fix SSE keepalive to use wall-clock timer, not progress callback** — SSE keepalive on a wall-clock timer. |
| [#1006](https://github.com/antirez/ds4/pull/1006) | OPEN | sscarduzio | +206/-0 | **server: keep SSE streams alive while tool-call output is withheld** — Keep SSE streams alive while tool-call output is withheld. |
| [#111](https://github.com/antirez/ds4/pull/111) | CLOSED | n30g30 | +66/-5 | **cancel prefill on client disconnect** — Cancel prefill on client disconnect. |
| [#242](https://github.com/antirez/ds4/pull/242) | OPEN | confiden | +28/-0 | **ds4_server: check if client disconnected to abort inference early** — Check client disconnect to abort inference early. |
| [#376](https://github.com/antirez/ds4/pull/376) | OPEN | adv0r | +85/-2 | **server: abort prefill when the client disconnects** — Abort prefill when the client disconnects. |
| [#707](https://github.com/antirez/ds4/pull/707) | MERGED | mcollina | +585/-57 | **Cancel server work when clients disconnect** — Cancel server work when clients disconnect. |
| [#785](https://github.com/antirez/ds4/pull/785) | OPEN | nazerim | +287/-11 | **fix: detect client disconnect on plain FIN; log cancelled jobs** — Detect client disconnect on plain FIN; log cancelled jobs. |
| [#198](https://github.com/antirez/ds4/pull/198) | CLOSED | mvanhorn | +136/-1 | **feat: optional --api-key flag for ds4-server bearer-token gating** — --api-key bearer gating. |
| [#269](https://github.com/antirez/ds4/pull/269) | OPEN | hexxyan | +98/-0 | **Add --api-key Bearer token authentication to ds4-server** — --api-key bearer token authentication. |
| [#442](https://github.com/antirez/ds4/pull/442) | CLOSED | mooming | +223/-0 | **Api key auth** — API key auth (earlier attempt). |
| [#44](https://github.com/antirez/ds4/pull/44) | CLOSED | calvinrp | +245/-7 | **Make CORS support opt-in** — Make CORS opt-in. |
| [#94](https://github.com/antirez/ds4/pull/94) | CLOSED | WebReflection | +61/-33 | **[proposal] - Allow CORS Headers for intranet / VPN purposes** — Allow CORS headers for intranet/VPN use. |
| [#1017](https://github.com/antirez/ds4/pull/1017) | OPEN | aaa2015 | +362/-56 | **server: add --reasoning and --alias CLI options** — --reasoning and --alias CLI options. |
| [#1307](https://github.com/antirez/ds4/pull/1307) | OPEN | dineshr93 | +97/-22 | **server: add -a/--alias to rename the OpenAI model id** — -a/--alias to rename the OpenAI model id. |
| [#456](https://github.com/antirez/ds4/pull/456) | OPEN | RiccardoFiorentini | +71/-6 | ** Add served model name option for server discovery** — Served model name option for discovery. |
| [#419](https://github.com/antirez/ds4/pull/419) | OPEN | aledesogusbusiness-hue | +3/-10 | **server: expose only the loaded model in /v1/models** — Expose only the loaded model in /v1/models. |
| [#287](https://github.com/antirez/ds4/pull/287) | OPEN | derogab | +96/-33 | **fix(server): expose loaded model metadata** — Expose loaded model metadata. |
| [#1102](https://github.com/antirez/ds4/pull/1102) | OPEN | beaglemoo | +625/-32 | **Add presence_penalty to server, CLI and agent sampling** — presence_penalty in server, CLI and agent sampling. |
| [#1104](https://github.com/antirez/ds4/pull/1104) | OPEN | cnsiva | +557/-68 | **Support server startup sampling defaults and multi-turn reasoning stripping** — Server startup sampling defaults + multi-turn reasoning stripping. |
| [#247](https://github.com/antirez/ds4/pull/247) | CLOSED | pminervini | +1891/-81 | **Add constrained decoding for JSON schema response formats** — Constrained decoding for JSON-schema response formats. |
| [#302](https://github.com/antirez/ds4/pull/302) | OPEN | pminervini | +1733/-63 | **Structured outputs (JSON etc.) via llguidance** — Structured outputs via llguidance. |
| [#841](https://github.com/antirez/ds4/pull/841) | OPEN | daniel-j-h | +376/-50 | **samplers: adds top-n-sigma sampler** — top-n-sigma sampler. |
| [#195](https://github.com/antirez/ds4/pull/195) | OPEN | ayourtch | +110/-0 | **opt-in sampler-level repetition guard** — Opt-in sampler-level repetition guard. |
| [#1319](https://github.com/antirez/ds4/pull/1319) | OPEN | nomishbhardwaj | +159/-1 | **server: add --loop-guard to steer replies out of short-cycle repetition loops** — --loop-guard to steer out of short-cycle repetition. |
| [#806](https://github.com/antirez/ds4/pull/806) | OPEN | audreyt | +372/-4 | **ds4-server: add --idle-timeout to free GPU and engine while idle** — --idle-timeout to free GPU/engine while idle. |
| [#718](https://github.com/antirez/ds4/pull/718) | OPEN | phierru | +1384/-0 | **Add a minimal web chat UI served by ds4-server** — Minimal web chat UI served by ds4-server. |
| [#808](https://github.com/antirez/ds4/pull/808) | OPEN | Davz33 | +9965/-1 | **Local browser chat UI for self-hosted ds4-server** — Local browser chat UI. |
| [#854](https://github.com/antirez/ds4/pull/854) | OPEN | MiklosPathy | +404/-21 | **Serve the llama.cpp web UI from ds4-server** — Serve the llama.cpp web UI from ds4-server. |
| [#147](https://github.com/antirez/ds4/pull/147) | OPEN | Chida82 | +1135/-13 | **A launcher for local coding-agent clients like Pi, Opencode, Copilot** — Launcher for local coding-agent clients (Pi, Opencode, Copilot). |
| [#1284](https://github.com/antirez/ds4/pull/1284) | OPEN | HDYS-TTBYS | +622/-71 | **Server: do not let chat content inject control tokens** — Stop chat content from injecting control tokens. |
| [#197](https://github.com/antirez/ds4/pull/197) | OPEN | mvanhorn | +146/-10 | **fix: sanitize user content against special-token injection in chat prompt rendering** — Sanitize user content against special-token injection. |
| [#1159](https://github.com/antirez/ds4/pull/1159) | CLOSED | chopchop-jiahao | +1936/-114 | **Keep chat marker strings in message content out of the special-token path** — Keep chat marker strings in message content out of the special-token path. |
| [#1226](https://github.com/antirez/ds4/pull/1226) | OPEN | Chida82 | +65/-25 | **Replace invalid UTF-8 with U+FFFD in server JSON output** — Replace invalid UTF-8 with U+FFFD in server JSON output. |
| [#815](https://github.com/antirez/ds4/pull/815) | OPEN | adriangalilea | +27/-0 | **server: drop a partial trailing UTF-8 sequence from finished text** — Drop a partial trailing UTF-8 sequence from finished text. |
| [#692](https://github.com/antirez/ds4/pull/692) | OPEN | rareba | +13/-11 | **server: preserve reasoning_content token boundaries** — Preserve reasoning_content token boundaries. |
| [#704](https://github.com/antirez/ds4/pull/704) | OPEN | Flor1an-B | +174/-25 | **Fix reasoning_effort tier mapping and context-gate misreading** — Fix reasoning_effort tier mapping and context-gate misreading. |
| [#686](https://github.com/antirez/ds4/pull/686) | OPEN | rell666 | +436/-82 | **reasoning-effort: add a fourth tier so 0731's `max` is actually reachable** — Fourth reasoning-effort tier so 0731's max is reachable. |
| [#1361](https://github.com/antirez/ds4/pull/1361) | OPEN | saralilyb | +22/-0 | **Render DeepSeek V4.1 effort for low and medium reasoning** — Render V4.1 effort for low and medium reasoning. |
| [#899](https://github.com/antirez/ds4/pull/899) | OPEN | nomishbhardwaj | +19146/-1280 | **server: classify generated text by the prompt thinking state, not think_mode alone** — Classify generated text by prompt thinking state. |
| [#1088](https://github.com/antirez/ds4/pull/1088) | OPEN | cropduster | +113/-1 | **server: recover unterminated reasoning as content when the turn completed** — Recover unterminated reasoning as content when the turn completed. |
| [#524](https://github.com/antirez/ds4/pull/524) | OPEN | stefanwichmann | +35/-3 | **server: surface unclosed thinking as reasoning_content, not content** — Surface unclosed thinking as reasoning_content. |
| [#665](https://github.com/antirez/ds4/pull/665) | CLOSED | datanerdie | +26/-2 | **server: route unterminated reasoning to reasoning_content, not content** — Route unterminated reasoning to reasoning_content. |
| [#1296](https://github.com/antirez/ds4/pull/1296) | CLOSED | timlawrenz | +55/-0 | **server: render blank reasoning as absent (fixes full re-prefill after reasoning-free turns)** — Render blank reasoning as absent (avoids full re-prefill). |
| [#856](https://github.com/antirez/ds4/pull/856) | OPEN | villemel | +75/-252 | **server: fix prompt-cache miss on whitespace-only thinking channels** — Fix prompt-cache miss on whitespace-only thinking channels. |
| [#150](https://github.com/antirez/ds4/pull/150) | MERGED | Ghatage | +21/-0 | **Add context-exceeded error with token counts** — MERGED. Context-exceeded error with token counts. |
| [#45](https://github.com/antirez/ds4/pull/45) | OPEN | Mirza-Samad-Ahmed-Baig | +25/-1 | **Validate HTTP Content-Length strictly** — Validate HTTP Content-Length strictly. |
| [#1139](https://github.com/antirez/ds4/pull/1139) | OPEN | moritzburgard | +629/-0 | **Reject malformed chunked HTTP request framing** — Reject malformed chunked HTTP request framing. |
| [#423](https://github.com/antirez/ds4/pull/423) | CLOSED | moritzburgard | +176/-0 | **Fix: ds4-server rejects HTTP requests using Transfer-Encoding: chunked** — Accept chunked Transfer-Encoding requests. |
| [#1131](https://github.com/antirez/ds4/pull/1131) | OPEN | namespaceMarcello | +60/-6 | **Read integer request seeds without rounding them through a double** — Read integer request seeds without rounding through a double. |
| [#885](https://github.com/antirez/ds4/pull/885) | OPEN | evandhoffman | +1/-1 | **server: reject NaN float arguments** — Reject NaN float arguments. |
| [#1304](https://github.com/antirez/ds4/pull/1304) | OPEN | potoior | +71/-7 | **server: accept OpenAI token-ID prompt arrays in /v1/completions** — Accept OpenAI token-ID prompt arrays in /v1/completions. |
| [#1012](https://github.com/antirez/ds4/pull/1012) | OPEN | kyuz0 | +823/-72 | **Server: preserve raw prompts in /v1/completions** — Preserve raw prompts in /v1/completions. |
| [#1162](https://github.com/antirez/ds4/pull/1162) | OPEN | Laurianti | +46/-2 | **server: report max_output_tokens as the Responses incomplete reason** — Report max_output_tokens as the Responses incomplete reason. |
| [#1161](https://github.com/antirez/ds4/pull/1161) | OPEN | Laurianti | +87/-8 | **server: report Anthropic stop_sequence when a client stop matches** — Report Anthropic stop_sequence when a client stop matches. |
| [#263](https://github.com/antirez/ds4/pull/263) | OPEN | cat0825 | +13/-0 | **Advertise deepseek-chat model alias** — Advertise a deepseek-chat model alias. |
| [#914](https://github.com/antirez/ds4/pull/914) | CLOSED | fcoury | +57/-13 | **Advertise model aliases for the loaded server family** — Advertise model aliases for the loaded server family. |
| [#994](https://github.com/antirez/ds4/pull/994) | CLOSED | Elvis-Luo | +214/-11 | **server: add explicit Flash and Vision thinking-mode aliases** — Explicit Flash and Vision thinking-mode aliases. |

### Agent / CLI functionality

| PR | Status | Author | Diff | Title / why it is eligible here |
|---:|---|---|---:|---|
| [#252](https://github.com/antirez/ds4/pull/252) | OPEN | FabioMalpezzi | +4224/-29 | **Add KV-backed agent context checkpoints** — KV-backed agent context checkpoints. |
| [#972](https://github.com/antirez/ds4/pull/972) | OPEN | rinaldofesta | +128/-0 | **agent: fork the current KV session without re-prefill** — Fork the current KV session without re-prefilling. |
| [#1295](https://github.com/antirez/ds4/pull/1295) | OPEN | HDYS-TTBYS | +734/-16 | **Agent: save exact token ids with KV sessions** — Save exact token ids with KV sessions (stops re-tokenize drift). |
| [#345](https://github.com/antirez/ds4/pull/345) | OPEN | maceip | +167/-14 | **Add headless agent control mode** — Headless agent control mode. |
| [#354](https://github.com/antirez/ds4/pull/354) | OPEN | omercelik | +3660/-36 | **Add Agent Client Protocol v1 support to ds4-agent** — Agent Client Protocol v1 support. |
| [#315](https://github.com/antirez/ds4/pull/315) | CLOSED | omercelik | +1358/-23 | **Add minimal Agent Client Protocol (ACP) stdio mode to ds4-agent** — Minimal ACP stdio mode. |
| [#573](https://github.com/antirez/ds4/pull/573) | OPEN | aovestdipaperino | +1213/-53 | **Add MCP client support to ds4-agent** — MCP client support in ds4-agent. |
| [#380](https://github.com/antirez/ds4/pull/380) | OPEN | fry69 | +354/-0 | **feat: add native Agent Skills support to ds4-agent** — Native Agent Skills support. |
| [#250](https://github.com/antirez/ds4/pull/250) | OPEN | FabioMalpezzi | +2620/-13 | **Add guarded Git support to ds4-agent** — Guarded Git support. |
| [#708](https://github.com/antirez/ds4/pull/708) | OPEN | Berserk-hub150 | +954/-0 | **agent: add before-response and after-response hooks** — before-response / after-response hooks. |
| [#479](https://github.com/antirez/ds4/pull/479) | OPEN | J3rr1ck | +177/-5 | **feat: add headless browser support with curl fallback for web tools** — Headless browser support with curl fallback for web tools. |
| [#232](https://github.com/antirez/ds4/pull/232) | MERGED | gmontana | +12/-0 | **agent: add --chdir working-directory option** — --chdir working-directory option. |
| [#1217](https://github.com/antirez/ds4/pull/1217) | OPEN | emilianbold | +11/-0 | **agent: stop a turn after repeated invalid tool calls** — Stop a turn after repeated invalid tool calls. |
| [#680](https://github.com/antirez/ds4/pull/680) | OPEN | JonasColmsjo | +22/-0 | **agent: tell the model when bash output was truncated** — Tell the model when bash output was truncated. |
| [#963](https://github.com/antirez/ds4/pull/963) | CLOSED | rinaldofesta | +41/-0 | **ds4-agent: fix every tool call failing on DeepSeek without --vision (+ regression test)** — Fix every tool call failing on DeepSeek without --vision. |
| [#982](https://github.com/antirez/ds4/pull/982) | CLOSED | zhangjun8823-gif | +16/-0 | **Fix agent tool results on text-only DeepSeek engines** — Fix agent tool results on text-only DeepSeek engines. |
| [#373](https://github.com/antirez/ds4/pull/373) | OPEN | rinaldofesta | +165/-13 | **Fix agent edit: accept [upto] markers indented or padded with blanks (+ golden cases)** — Accept [upto] markers indented or blank-padded in edit calls. |
| [#421](https://github.com/antirez/ds4/pull/421) | OPEN | aledesogusbusiness-hue | +2/-0 | **agent: reject edit calls whose new= text contains [upto]** — Reject edit calls whose new= text contains [upto]. |
| [#790](https://github.com/antirez/ds4/pull/790) | OPEN | alangiu-gif | +193/-0 | **agent+server: recover when a tool-call marker is truncated by the token budget** — Recover when a tool-call marker is truncated by the token budget. |
| [#1355](https://github.com/antirez/ds4/pull/1355) | OPEN | nomishbhardwaj | +422/-13 | **server: stream the text held at a tool-call marker when the final parse finds no call** — Stream text held at a tool-call marker when the final parse finds no call. |
| [#1071](https://github.com/antirez/ds4/pull/1071) | OPEN | alexph-dev | +51/-6 | **server: decode an open tool call past a stop token** — Decode an open tool call past a stop token. |
| [#1163](https://github.com/antirez/ds4/pull/1163) | OPEN | nazerim | +61/-3 | **Unterminated tool call: defer to the parse-failure recovery instead of erroring the turn** — Unterminated tool call: defer to parse-failure recovery. |
| [#391](https://github.com/antirez/ds4/pull/391) | CLOSED | rowantrollope | +2541/-11 | **Add teaching mode to ds4-agent, with teach-bench benchmark** — Teaching mode + teach-bench. |
| [#696](https://github.com/antirez/ds4/pull/696) | OPEN | kk1987 | +2817/-133 | **Render chat markdown in the ds4 CLI** — Render chat markdown in the CLI. |
| [#699](https://github.com/antirez/ds4/pull/699) | OPEN | kk1987 | +1134/-93 | **Add numbered paste placeholders and true multi-row input** — Numbered paste placeholders and multi-row input. |
| [#323](https://github.com/antirez/ds4/pull/323) | OPEN | rowantrollope | +13/-3 | **Echo ds4-agent prompts and slash commands in scrollback** — Echo agent prompts and slash commands in scrollback. |
| [#336](https://github.com/antirez/ds4/pull/336) | OPEN | rowantrollope | +212/-5 | **Default save prompt and wrap assistant prose** — Default save prompt, wrap assistant prose. |
| [#367](https://github.com/antirez/ds4/pull/367) | MERGED | fry69 | +90/-2 | **fix(agent): restore raw mode** — Restore raw mode. |
| [#426](https://github.com/antirez/ds4/pull/426) | OPEN | ljubomirj | +19/-3 | **Handle modified Enter as newline in multiline linenoise** — Handle modified Enter as newline in multiline linenoise. |
| [#1350](https://github.com/antirez/ds4/pull/1350) | OPEN | pierrei | +262/-9 | **Agent: Option/Alt/Ctrl + arrows/backspace** — Option/Alt/Ctrl + arrows and backspace in the agent TUI. |
| [#886](https://github.com/antirez/ds4/pull/886) | OPEN | evandhoffman | +53/-10 | **cli: add --version to every binary** — --version for every binary. |
| [#843](https://github.com/antirez/ds4/pull/843) | OPEN | neomantra | +4/-1 | **engine: skip the single-instance lock for --inspect** — Skip the single-instance lock for --inspect. |
| [#1108](https://github.com/antirez/ds4/pull/1108) | OPEN | namespaceMarcello | +39/-0 | **Refuse the agent TUI without a terminal before loading the model** — Refuse the agent TUI without a terminal before loading the model. |
| [#556](https://github.com/antirez/ds4/pull/556) | OPEN | AnandSundar | +817/-12 | **Add ds4-doctor self-diagnostic binary** — ds4-doctor self-diagnostic binary. |
| [#54](https://github.com/antirez/ds4/pull/54) | OPEN | superbling | +24/-10 | **Don't kill the REPL on /ctx with invalid input** — Don't kill the REPL on /ctx with invalid input. |
| [#55](https://github.com/antirez/ds4/pull/55) | OPEN | superbling | +11/-13 | **Keep the chat session when /ctx fails to recreate it** — Keep the chat session when /ctx fails to recreate it. |

### KV-store, tokenizer and core-path work that changes real-world speed

| PR | Status | Author | Diff | Title / why it is eligible here |
|---:|---|---|---:|---|
| [#1219](https://github.com/antirez/ds4/pull/1219) | OPEN | emilianbold | +1232/-239 | **Make the BPE tokenizer and detokenizer linear** — Linear BPE tokenizer and detokenizer (removes per-symbol malloc/hash). |
| [#873](https://github.com/antirez/ds4/pull/873) | OPEN | Flor1an-B | +137/-27 | **tokenizer: fix bpe_emit_piece's O(n^2) merge loop (#853)** — Fix bpe_emit_piece's O(n^2) merge loop (CJK/noisy text). |
| [#1027](https://github.com/antirez/ds4/pull/1027) | OPEN | wbllcbbg-ai | +168/-1 | **Make BPE merging O(n log n) for large CJK pieces** — O(n log n) BPE merging for large CJK pieces. |
| [#1346](https://github.com/antirez/ds4/pull/1346) | OPEN | giuliowaitforitdavide | +974/-115 | **fix(tokenizer): match the HF DeepSeek V4 pre-tokenizer splits** — Match the HF DeepSeek V4 pre-tokenizer splits (correctness of token counts). |
| [#82](https://github.com/antirez/ds4/pull/82) | CLOSED | GGraziadei | +3/-5 | **Fuse block-sum accumulation into `ds4_quantize_row_q8_K pass`** — Fuse block-sum accumulation into the q8_K quantize row pass. |
| [#652](https://github.com/antirez/ds4/pull/652) | CLOSED | tylerwagler | +110743/-166420 | **moe: stage the IQ2 dictionary on every path in the gate/up tile kernels** — Stage the IQ2 dictionary on every path in the gate/up tile kernels. 277k-line diff - almost certainly rebase churn, inspect before trusting. |
| [#1096](https://github.com/antirez/ds4/pull/1096) | OPEN | namespaceMarcello | +21/-5 | **Compare the restored gate timeout with what the kernel keeps** — Compare the restored gate timeout with what the kernel keeps. |
| [#1331](https://github.com/antirez/ds4/pull/1331) | OPEN | nazerim | +10/-0 | **Clear transient buffers on shared-event drain success paths** — Clear transient buffers on shared-event drain success paths. |
| [#550](https://github.com/antirez/ds4/pull/550) | CLOSED | unsaltedbutter-ai | +35/-13 | **feat(kvstore): decay eviction freshness and split hit half-life by role** — Decay eviction freshness and split hit half-life by role. |
| [#903](https://github.com/antirez/ds4/pull/903) | OPEN | JordiPosthumus | +85/-7 | **kvstore: save continued checkpoints after crossed interval frontiers** — Save continued checkpoints after crossed interval frontiers. |
| [#1340](https://github.com/antirez/ds4/pull/1340) | OPEN | emilianbold | +116/-18 | **server: align the continued KV checkpoint step with the prefill chunk schedule** — Align the continued KV checkpoint step with the prefill chunk schedule. |
| [#1342](https://github.com/antirez/ds4/pull/1342) | OPEN | emilianbold | +74/-3 | **server: write a continued KV checkpoint at the first chunk past each step** — Write a continued checkpoint at the first chunk past each step. |
| [#1345](https://github.com/antirez/ds4/pull/1345) | OPEN | emilianbold | +8/-1 | **DeepSeek V4.1: make layer-major prefill chunk boundaries saveable** — Make V4.1 layer-major prefill chunk boundaries saveable. |
| [#1155](https://github.com/antirez/ds4/pull/1155) | OPEN | emilianbold | +260/-17 | **Fix misleading prefill progress and false live cache hits after a backend state reset** — Fix misleading prefill progress and false live cache hits after a backend reset. |
| [#1000](https://github.com/antirez/ds4/pull/1000) | OPEN | aaa2015 | +60/-2 | **server: avoid full prefix rewind when speculative decode stops** — Avoid a full prefix rewind when speculative decode stops. |
| [#206](https://github.com/antirez/ds4/pull/206) | OPEN | abhay | +10/-6 | **mtp: make speculation disable skip draft work** — Make speculation-disable actually skip the draft work. |
| [#371](https://github.com/antirez/ds4/pull/371) | OPEN | pandysp | +166/-2 | **Add continuous depth-1 MTP speculation (DS4_MTP_CONTINUOUS)** — Continuous depth-1 MTP speculation. |
| [#381](https://github.com/antirez/ds4/pull/381) | OPEN | pandysp | +3/-0 | **Clamp MTP draft depth to the prefill capacity** — Clamp MTP draft depth to the prefill capacity. |
| [#385](https://github.com/antirez/ds4/pull/385) | OPEN | pandysp | +12/-1 | **Skip MTP probes while drafts go unused** — Skip MTP probes while drafts go unused. |
| [#797](https://github.com/antirez/ds4/pull/797) | OPEN | Flor1an-B | +64/-17 | **mtp: verify draft>=2 exactly by default, not with the batch verifier (#750)** — Verify draft>=2 exactly by default instead of with the batch verifier. |
| [#1167](https://github.com/antirez/ds4/pull/1167) | OPEN | emilianbold | +728/-12 | **Add n-gram prompt-lookup speculative drafting** — N-gram prompt-lookup speculative drafting. |
| [#1168](https://github.com/antirez/ds4/pull/1168) | OPEN | emilianbold | +1365/-12 | **Back off speculative drafting on consecutive rejected proposals** — Back off speculative drafting on consecutive rejected proposals. |
| [#396](https://github.com/antirez/ds4/pull/396) | OPEN | rwl4 | +497/-7 | **Add env-gated prompt-lookup speculative decoding for greedy generation** — Env-gated prompt-lookup speculative decoding for greedy generation. |
| [#261](https://github.com/antirez/ds4/pull/261) | OPEN | hexxyan | +1678/-129 | **Add suffix-tree speculative decoding for repetitive/agentic generation patterns** — Suffix-tree speculative decoding for repetitive/agentic output. |
| [#358](https://github.com/antirez/ds4/pull/358) | MERGED | pandysp | +158/-2 | **fix: speculative verify with --mtp-draft > 2 commits wrong tokens** — MERGED. Fix speculative verify with --mtp-draft > 2 committing wrong tokens. |

## Already merged — present in this checkout

These are in `main` at `b3f5018`; listed so you do not re-chase them.
- [#1073](https://github.com/antirez/ds4/pull/1073) — Speed up DeepSeek V4.1 Flash on Metal
- [#1261](https://github.com/antirez/ds4/pull/1261) — Pipeline V4.1 single-host decode command buffers
- [#1262](https://github.com/antirez/ds4/pull/1262) — Optimize V4.1 long-context decode
- [#1034](https://github.com/antirez/ds4/pull/1034) — metal: reduce decode synchronization for DeepSeek V4.1 Flash SSD streaming
- [#578](https://github.com/antirez/ds4/pull/578) — metal: restore streamed-expert mlock pinning (fixes #532)
- [#755](https://github.com/antirez/ds4/pull/755) — Decode optimizations pre-M5 and M5 kernels Q2 and mxfp4 focus
- [#1127](https://github.com/antirez/ds4/pull/1127) — Speed up callback-driven Metal prefill with layer overlap
- [#264](https://github.com/antirez/ds4/pull/264) — Add wide-token MoE prefill tiles (n64/n128 mul_mm_id)
- [#1135](https://github.com/antirez/ds4/pull/1135) — Fix future-token leakage in Metal batched compressed attention
- [#1245](https://github.com/antirez/ds4/pull/1245) — Allow up to 256 images per server request
- [#91](https://github.com/antirez/ds4/pull/91) — feat(server): add /v1/responses (OpenAI Responses API) for Codex CLI
- [#707](https://github.com/antirez/ds4/pull/707) — Cancel server work when clients disconnect
- [#150](https://github.com/antirez/ds4/pull/150) — Add context-exceeded error with token counts
- [#232](https://github.com/antirez/ds4/pull/232) — agent: add --chdir working-directory option
- [#367](https://github.com/antirez/ds4/pull/367) — fix(agent): restore raw mode
- [#358](https://github.com/antirez/ds4/pull/358) — fix: speculative verify with --mtp-draft > 2 commits wrong tokens

## Deliberately excluded

| Group | PRs | Why |
|---|---:|---|
| CUDA / multi-GPU NVIDIA | ~112 | wrong backend for M3 |
| ROCm / Strix Halo / gfx1151 | ~71 | wrong backend |
| DGX Spark, Jetson, Vulkan, Windows/MinGW | ~20 | wrong platform |
| GLM 5.x / Qwen3.8 / V4 PRO / Laguna / Kimi / MiniMax / MiMo / Flint / Kolibri / Inkling | ~150 | other models |
| x86 AVX2/AVX512/AMX, TBB, NUMA, `-march=native` | ~15 | Apple Silicon does not use these |
| M5-only Metal 4 / TensorOps work | 5 | M3 has no Metal 4 tensor units |
| Docs, typos, benchmark-result-only PRs, README edits | ~120 | no perf or capability change |
| Pure memory-safety hardening (GGUF bounds checks, NaN parsing, double-free) | ~20 | hardening, not perf/feature — but worth a pass before exposing `ds4-server` |

## Suggested reading order

**Start here (small, measurable, low conflict risk):**
1. [#1041](https://github.com/antirez/ds4/pull/1041) — 42 lines, +37% decode, bit-exact. The single best effort/reward ratio in the list.
2. [#1043](https://github.com/antirez/ds4/pull/1043) — 5 lines, +2.3% decode, greedy-identical.
3. [#1072](https://github.com/antirez/ds4/pull/1072) — 8 lines, concurrent Engram reader for single-token decode.
4. [#1286](https://github.com/antirez/ds4/pull/1286) + [#1290](https://github.com/antirez/ds4/pull/1290) — weight-row reuse for 2–8 row decode batches (draft/verify).
5. [#770](https://github.com/antirez/ds4/pull/770) — 19 lines, re-enables 15 fusion sites that literal `M3`/`M5` whitelists skipped.

**Then the streaming-shaped wins** (the M3 bottleneck):

6. [#1033](https://github.com/antirez/ds4/pull/1033) — slab residency, the largest reported streaming win (0.25 → 13 tok/s on M2 Ultra 192 GB).
7. [#1067](https://github.com/antirez/ds4/pull/1067) — one command-buffer wait per token + threaded Engram reads, +45% on M3 Ultra.
8. [#1321](https://github.com/antirez/ds4/pull/1321) — seed the expert cache from a routing hotlist so the first decode turns stop missing.
9. [#1125](https://github.com/antirez/ds4/pull/1125) — slot leaks / in-flight recycling / prune hang in the streaming expert cache.
10. [#848](https://github.com/antirez/ds4/pull/848) → [#849](https://github.com/antirez/ds4/pull/849) — packed expert file and router-lookahead prefetch (byte-identical output).

**If you want a fully resident model:** [#1237](https://github.com/antirez/ds4/pull/1237) (Q1 UD-IQ1_S, 128 GiB Mac) — the only path off SSD streaming on an M3 Max.

**Big diffs, big claims, review accordingly:** [#1042](https://github.com/antirez/ds4/pull/1042), [#1090](https://github.com/antirez/ds4/pull/1090), [#952](https://github.com/antirez/ds4/pull/952), [#799](https://github.com/antirez/ds4/pull/799), [#230](https://github.com/antirez/ds4/pull/230).

## Stacking and conflict notes
- [#1042](https://github.com/antirez/ds4/pull/1042) stacks on [#1041](https://github.com/antirez/ds4/pull/1041).
- [#830](https://github.com/antirez/ds4/pull/830) → [#831](https://github.com/antirez/ds4/pull/831) → [#832](https://github.com/antirez/ds4/pull/832) are a series; take them in order.
- [#1282](https://github.com/antirez/ds4/pull/1282) stacks on [#1279](https://github.com/antirez/ds4/pull/1279); [#1283](https://github.com/antirez/ds4/pull/1283) stacks on [#1089](https://github.com/antirez/ds4/pull/1089).
- [#849](https://github.com/antirez/ds4/pull/849) stacks on [#848](https://github.com/antirez/ds4/pull/848); [#258](https://github.com/antirez/ds4/pull/258) is the base of [#243](https://github.com/antirez/ds4/pull/243).
- Duplicate/near-duplicate pairs to pick one from: #416/#418, #90/#630, #1086/#857, #151/#194/#224/#227/#238/#245 (SSE keepalive), #198/#269/#442 (API keys), #44/#94 (CORS), #1095/#1156 (GGUF block sizes), #686/#704 (reasoning tiers), #1020/#983 (tokenizer fingerprint).

## Caveat on tuning claims

Several PRs report numbers on **M3 Ultra 512 GB** with the model resident in a way an M3 Max cannot reproduce. Read them as evidence that the synchronisation/blank-dispatch work matters, not as a predicted tok/s for your machine. The same caveat applies to "bit-exact" claims: [#1178](https://github.com/antirez/ds4/pull/1178)'s author publicly retracted an earlier bit-identical claim.

---

Generated by scanning the GitHub API; no model was downloaded and no inference was run.
