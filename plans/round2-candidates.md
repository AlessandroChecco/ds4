# Round 2 candidates — DS4.1 Flash 1017 (SSD streaming) + Qwen4-35B-A3B, M3 Max 128 GB

Follow-up to [DS41_M3_PR_SURVEY.md](../DS41_M3_PR_SURVEY.md) and
[PR_TRIAL_PLAN.md](../PR_TRIAL_PLAN.md). Snapshot: 907 PRs (was 890).
This round every candidate was checked for **staleness** and **superseded**
status before ranking, which is what the #1041 trial showed matters.

Machine: Apple M3 Max, 128 GB, macOS 26.4.1. Model:
`DeepSeek-V4.1-Flash-1017-IQ2_XXS-Q2_K-imatrix.gguf` (340.60 GiB, sha256
`5296e85f…2ce93a`), `--ssd-streaming --power 100`.

## Headline

1. **Qwen4-35B-A3B is not supported by `main`** — only "Qwen3.8 Flash Next"
   (`DS4_SHAPE_QWEN4_EXP = Qwen3.8 Flash Next`, 49 layers, 512 experts).
   Two open PRs add it, and they compete: **#1389** vs **#1393**.
2. **All 20 new PRs sit on current `main`** (`b3f5018`), so no merge-base
   archaeology is needed for them — unlike the previous crop.
3. **Best DS4.1 streaming candidate is #1321** (V4.1 expert-cache hotlist):
   fresh, targets exactly the streamed Q2 GGUF, and `main` already ships the
   same mechanism for other models.
4. Four new "M3 Ultra" PRs are **hard-gated on the device name** and do nothing
   on an M3 Max unless the gate is widened — one of them (#1385) targets our
   exact quantization and is worth widening.

---

## Target A — Qwen4-35B-A3B on M3 Max

Two independent bring-ups, both based on `b3f5018`, both touching `ds4.c`,
`ds4_cli.c`, `ds4_server.c`, `ds4_kvstore.c` and `docs/MODELS.md` → **mutually
conflicting; pick one.**

| | [#1389](https://github.com/antirez/ds4/pull/1389) (m3ftwz) | [#1393](https://github.com/antirez/ds4/pull/1393) (GiorgioOppo) |
|---|---|---|
| Title | Add Qwen4-35B-A3B support | Support Qwen4-35B-A3B GGUF on Metal and accelerate BF16 prefill |
| Size | 18 files, +1160/−143 | 13 files, +1456/−127 |
| Approach | reuses existing Flash Next kernels; adds Qwen4 tokenizer, chat format, tool calls, `--mtp`, vision | same model on Metal, plus **dedicated 2/3-token MTP verification kernels** in `metal/qwen4.metal` |
| Weights | Q8_0, **74.14 GiB** total (≈36 GiB resident + 38.15 GiB BF16 n-gram table read on demand) | `Qwen4-35B-A3B-Q4_K-Routed-BF16.gguf`: 22.70 GiB resident + 38.15 GiB n-gram table on demand |
| Download | **yes** — `./download_model.sh qwen4-35b-q8`, `… qwen4-35b-vision` | not provided; you must locate/build that GGUF |
| Validation | next-token comparison vs llama.cpp, predictor/vision/tools/checkpoint tests | greedy token + FP32 logit match across 32 verification cycles |
| Bench hardware | **M3 Max 40-core, 64 GB** | M1 Max 32-core, 64 GB |
| Bench | prefill 984 t/s @2k → 796 @65k; decode 54.3 → 46.1 t/s (MTP off) | decode 26.07 → 33.70 t/s with MTP (**+22.6%**) |

**Recommendation: #1389 first.** It is self-contained, ships a download target,
was validated against llama.cpp, and its numbers are from *this* GPU family
(M3 Max) rather than M1. On 128 GB the 74.14 GiB footprint is comfortable.

Then treat #1393 as an **optional optimisation**, not an alternative: its value
is the MTP verify kernels (+22.6% decode with MTP on). Ask the author to rebase
onto #1389, or port only `metal/qwen4.metal` + the `ds4_gpu.h`/`ds4_metal.m`
hooks. Do not merge both as-is.

Note for both: weights are **resident** (35B total / 3B active — no expert
streaming), but the 38.15 GiB n-gram table is read on demand, so a local SSD
still matters for the first pass.

## Target B — DeepSeek V4.1 Flash 1017, SSD streaming

### Tier 1 — fresh, applies as-is, aimed at our exact setup

| PR | Size | Why it fits |
|---|---|---|
| [#1321](https://github.com/antirez/ds4/pull/1321) | 1946/−2 | **Best candidate.** Adds a baked-in V4.1 expert hotlist (`ds4_streaming_hotlist_v41.inc`) + `gguf-tools/hotlist_to_inc.py`, generated from the `ds41f-q2` download. `main` already ships the same mechanism for Flash (`ds4_streaming_hotlist.inc`) and GLM 5.2 — V4.1 has none, so first decode turns pay cold misses on a 341 GiB streamed model. |
| [#1383](https://github.com/antirez/ds4/pull/1383) | 7 files, +211/−63 | Packs V4.1 Metal candidate masks to 1 bit per block, carry ops copy packed rows. No device gate → applies to M3 Max. Mostly memory traffic at long ctx. |
| [#1392](https://github.com/antirez/ds4/pull/1392) | 3 files, +89/−2 | Stops prefill on continued-KV frontiers so `--kv-cache-continued-interval-tokens` checkpoints actually land. Server/long-context correctness, relevant at your `--ctx 262144`. |

### Tier 2 — fresh, but **gated on `ds4_gpu_device_name_contains("M3 Ultra")`**

These do nothing on an M3 Max as written. The gate is a one-line local change;
the risk is that nobody measured them on a Max.

| PR | Size | What it does | Our interest |
|---|---|---|---|
| [#1385](https://github.com/antirez/ds4/pull/1385) | +20/−3 | 32×32 fused gate/up tile for V4.1 **IQ2_XXS** + tail-culling **Q2_K** down | **Exactly our quantization.** Highest interest of the four. |
| [#1384](https://github.com/antirez/ds4/pull/1384) | +7/−2 | share selected KV across 16 heads in V4.1 prefill | tiny, prefill-only |
| [#1387](https://github.com/antirez/ds4/pull/1387) | +108/−24 | reuse indexer keys across 16 queries | prefill indexer |
| [#1388](https://github.com/antirez/ds4/pull/1388) | +96/−0 | causal top-512 block sort pruning | indexer top-k |

Order to try: **#1385** (widen gate, measure, revert if flat), then #1388/#1387
as a pair. Expect the M3 Ultra gains **not** to transfer; the value is finding
out cheaply whether the tile shape helps a 40-core M3 Max too.

### Tier 3 — stale but genuinely absent from `main`

| PR | Behind `main` | Status check | Note |
|---|---:|---|---|
| [#1043](https://github.com/antirez/ds4/pull/1043) | 351 | `main` still requires `DS4_METAL_ENABLE_Q4_GROUP6_EXPERT_TABLE`; the PR adds the no-env branch | +2.3% decode claimed; the touched regions still exist (`ds4_metal.m:42689`, `:44956`), so a rebase is plausible. Diff adds no streaming exclusion — verify under `--ssd-streaming`. |
| [#1033](https://github.com/antirez/ds4/pull/1033) | 244 | `slab_residency` absent from `main` | the big one: M2 Ultra 192 GB went 0.25 → 13 t/s by fixing multi-second submits. Unknown on an M3 Max with an 80 GiB cache. |
| [#1286](https://github.com/antirez/ds4/pull/1286) / [#1290](https://github.com/antirez/ds4/pull/1290) | 244 | needs rebase + verification | q8_0 / f16 weight-row reuse for 2–8 decode rows (draft/verify batches). |
| [#1267](https://github.com/antirez/ds4/pull/1267) | 244 | needs rebase | four indexer rows per SIMD group. |

### Skip — verified superseded or out of scope

| PR | Reason |
|---|---|
| [#1041](https://github.com/antirez/ds4/pull/1041) | **Already in `main`** — see [pr-1041.md](pr-1041.md). Queueing ships via #1034/#1261, plus `queued_head`. |
| [#1067](https://github.com/antirez/ds4/pull/1067) | `DS4_METAL_V41_DECODE_FLUSH_LAYERS` already exists in `main` (301 behind). |
| [#1042](https://github.com/antirez/ds4/pull/1042) | Same 351-commit vintage as #1041; `main` has `queued_head` and *reverted* a stronger pre-encode (`72ccf36`). Rebase only if #1043 work reopens this area. |
| [#830](https://github.com/antirez/ds4/pull/830) / [#832](https://github.com/antirez/ds4/pull/832) | 572 / 354 behind; the indexer prefill series was reworked on `main`. |
| [#1378](https://github.com/antirez/ds4/pull/1378) / [#1379](https://github.com/antirez/ds4/pull/1379) | V4.1 DSpark speculation (batched / session-history drafting). Needs the DSpark support GGUF, which you do not have (only `DeepSeek-V4.1-Flash-Vision.gguf`). Revisit if you add it. |
| [#1382](https://github.com/antirez/ds4/pull/1382) | Recurrent-depth (R5-A@250 adapter), `DS4_V41_LOOP_ADAPTER` — experimental capability, not a speed win. |
| [#1377](https://github.com/antirez/ds4/pull/1377) | Vulkan backend for **Qwen3.8** (not Qwen4), 18.8k lines, MoltenVK on macOS. Out of scope. |
| [#1374](https://github.com/antirez/ds4/pull/1374) | `ds4-eval` grading rule; eval suite has no V4.1 cases anyway. |

## Suggested order

1. **#1321** — streaming cold start, our exact GGUF, tiny risk. Measure
   `gen_first_ms` and steady decode on a cold cache.
2. **#1389** — Qwen4 bring-up (new capability); 74 GiB download.
3. **#1385 with a widened gate** — cheap test of whether M3 Ultra tile tuning
   transfers to a 40-core M3 Max.
4. **#1383**, **#1392** — small, independent.
5. **#1043** (rebase) then **#1033** — only after the cheap wins are in.

## How each is measured (unchanged from the plan)

All of these are based on current `main`, so the #1041 trap does not apply:
build, run the model-free suite, gate on full-vocabulary logit identity at
2048/4096 ctx, then speed.

- **#1321**: cold-cache decode. Compare the first ~50 decode tokens with a
  purged page cache, before and after; `gen_first_ms` in the bench CSV is the
  signal, steady-state decode should be flat.
- **#1389 / #1393**: different model, so no V4.1 logit gate. Use greedy token
  equality against `main` on fixed prompts, MTP on/off, and the PR's own
  llama.cpp comparison as a sanity check. Verify `--mtp` actually helps on
  128 GB before enabling it by default.
- **#1385 (widened)**: prefill-only. Use `metal_prefill_variant_bench` if an env
  switch exists, else interleaved `ds4-bench` at 8k/32k; must be bit-identical.
- **#1043**: rebase, then the #1041 recipe (identity + in-build A/B). Confirm the
  group6 table actually engages under `--ssd-streaming`.
- **#1033**: measure cold start and long-context decode; this one changes
  residency behaviour, so watch memory and swap, not just tok/s.

## Caveats

- Every "M3 Ultra" number in these PRs was measured on a different memory
  configuration. Treat them as "the code path matters", never as expected tok/s.
- The two Qwen4 PRs cannot coexist as-is; decide before spending time.
- #1321's hotlist is generated from the `ds41f-q2` recipe — if your IQ2_XXS/Q2_K
  imatrix file routes differently from the reference download, the hotlist will
  be less effective. That is measurable: compare with and without
  `DS4_METAL_DISABLE_STREAMING_EXPERT_HOTLIST`.
