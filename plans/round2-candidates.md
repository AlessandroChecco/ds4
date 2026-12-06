# Round 2 candidates — DS4.1 Flash 1017 (SSD streaming) + Qwen4-35B-A3B, M3 Max 128 GB

Follow-up to [DS41_M3_PR_SURVEY.md](../DS41_M3_PR_SURVEY.md) and
[PR_TRIAL_PLAN.md](../PR_TRIAL_PLAN.md). Snapshot: 907 PRs (was 890). Every
candidate below was checked for **staleness** (commits behind `main`) and
**superseded** status — the two traps the #1041 trial exposed.

Machine: Apple M3 Max, 128 GB, macOS 26.4.1. Model:
`DeepSeek-V4.1-Flash-1017-IQ2_XXS-Q2_K-imatrix.gguf` (340.60 GiB, sha256
`5296e85f…2ce93a`), `--ssd-streaming --power 100`.

---

## 0. Background: the four mechanisms involved

Four subsystems show up repeatedly below. Each PR is a change to one of them,
so it helps to know what they do before reading the list.

**Streaming expert cache + hotlist.** With `--ssd-streaming` the routed experts
are never resident: the engine keeps a bounded cache of expert slabs on the SSD
(e.g. 80.6 GiB of an 81 000-expert space for our GGUF) and reads misses per
token. The cache starts cold, so the first decode turns after a prompt pay disk
reads. A **hotlist** is a static, priority-ordered `{layer, expert}` table baked
into the binary (`ds4_streaming_hotlist.inc` for Flash, `…_glm52.inc` for GLM
5.2); at startup the engine preloads those experts so the first turns hit. It is
skipped with `--ssd-streaming-cold` or `DS4_METAL_DISABLE_STREAMING_EXPERT_HOTLIST`.

**Candidate masks and carry formats.** The V4.1 indexer picks candidate blocks
per layer and carries that selection into the next token's sparse attention. The
selection is stored as a mask and rewritten every step (`ds41_carry_words`,
`DS4_V41_CARRY_MASK`); in `main` a mask element costs a `float` per candidate
block, and carry operations rewrite whole rows.

**Indexer prefill.** Long-context prefill is dominated by the indexer: it scores
compressed rows, sorts blocks, and keeps the top 512. Several PRs retile this
loop — tile size, how many heads/queries share a staged key row, and how the
top-k sort is pruned.

**Continued KV checkpoints.** With `--kv-cache-continued-interval-tokens N` the
server periodically writes a resumable checkpoint while a long prompt is still
being prefilled, but only when the live position lands exactly on a multiple of
`N`. Prefill advances in chunks, so in practice positions can jump over the
frontier and no checkpoint is written.

One more thing worth knowing before the list: four new PRs gate on
`ds4_gpu_device_name_contains("M3 Ultra")`. That string is matched against the
Metal device name, so on an M3 Max they are inert code until the gate is widened.

---

## 1. Target A — Qwen4-35B-A3B

`main` supports **Qwen3.8 Flash Next** (`DS4_SHAPE_QWEN4_EXP`: 49 layers, 2560
embd, 512 experts, top-10) and a tiny test variant. It has no Qwen4-35B-A3B
support at all: no shape entry, no tokenizer/chat template, no download target.
Two open PRs add it and they edit the same files (`ds4.c`, `ds4_cli.c`,
`ds4_server.c`, `ds4_kvstore.c`, `docs/MODELS.md`) — **they conflict; take one.**

Model shape as added by #1389: 41 layers, 2048 embd, 248320 vocab, 16 heads,
2 KV heads, 256 experts with top-8, one shared expert. Same "Flash Next" kernel
family (repeating sequence of three Gated DeltaNet layers), so both PRs reuse
existing GPU kernels rather than writing a new model backend.

### #1389 — "Add Qwen4-35B-A3B support" (m3ftwz)

**What it does.** Registers `DS4_SHAPE_QWEN4_35B` and selects it at load time by
`n_embd == 2048`; adds the Qwen4 tokenizer and chat format, tool-call parsing,
the embedded multi-token predictor (`--mtp`) and an optional vision encoder
wired through `ds4_agent.c`/`ds4_server.c`/`ds4_kvstore.c`; adds
`./download_model.sh qwen4-35b-q8` and `… qwen4-35b-vision` plus a 74.14 GiB
GGUF whose header carries a 38.15 GiB BF16 **n-gram table** that is read on
demand; and adds `gguf-tools/qwen4_35b_q8.py` + `qwen4_native_ngrams.py` to
build/verify that file.

**What that means on your machine.** Weights are **resident** — 35B total but
3B active, ~36 GiB at Q8 — so this is not a streaming model; only the n-gram
table streams from SSD. 74.14 GiB on disk, roughly 40 GiB of it resident at
load, is comfortable in 128 GB. Reported on an **M3 Max 40-core / 64 GB**:
prefill 984 t/s at 2k degrading to 796 t/s at 65k, decode 54.3 → 46.1 t/s with
MTP **off**.

**Evidence and gaps.** Validated against llama.cpp on a fixed next-token
comparison; predictor, vision, tool-call replay and checkpoint restore tests
pass. CUDA is untested by the author. Native-speculation quality is only as good
as the embedded predictor, and the PR's numbers are MTP-off, so the decode
ceiling is higher than reported and unmeasured.

18 files, +1160/−143.

### #1393 — "Support Qwen4-35B-A3B GGUF on Metal and accelerate BF16 prefill" (GiorgioOppo)

**What it does.** Also brings the model up on Metal, but the distinguishing work
is in `metal/qwen4.metal`: dedicated **two- and three-token MTP verification
kernels** that share BF16 projections across the drafted tokens and reuse Q4_K
weights when tokens route to the same expert, plus BF16 prefill tuning aimed at
M1 Max. It also carries the on-demand BF16 n-gram table (38.15 GiB) in a
`Q4_K-Routed-BF16` GGUF with 22.70 GiB resident.

**What that means on your machine.** Same model, much smaller resident
footprint, and MTP becomes materially faster: on an M1 Max 32-core it reports
decode 26.07 → 33.70 t/s with MTP (+22.6%, worst case +13.7% at 32k), with all
640 greedy token IDs matching and FP32 target logits identical across 32
verification cycles at depths 2 and 3. Those absolute numbers are M1 Max with a
Q4 recipe, so they do not predict your M3 Max throughput — the useful signal is
that the verify kernels cut MTP cost roughly in proportion.

**Gaps.** No `download_model.sh` target; the GGUF it benchmarks is not published
by the PR. Bigger diff in the Metal sources.

13 files, +1456/−127.

### What the #1389 discussion adds (checked 2026-12-06)

The thread is not a formality — it moved the branch:

- **A cache bug was found in real agent use.** Flor1an-B ran the PR on an M5 Max
  128 GB (Q8 GGUF, benchmark plus OpenCode sessions) and hit a live KV miss with
  `reason=token-mismatch`: the previous answer decoded to the same bytes but with
  a different token split, so the server discarded a 20 480-token checkpoint and
  replayed from zero (12.9 s wasted). The author folded in the fix and then made
  the loader **check a checkpoint's saved token IDs before restoring it**
  (`15130f3`, `c887055`). Re-validated on the same machine: 20 805/20 480 entries
  are now rejected by token IDs without loading payloads, the 16 384 checkpoint
  is restored, and the turn prefills 4 435 tokens (3.1 s) instead of replaying.
- **A gap remains, and it is #1392.** Continued checkpoints are almost never
  written during agent tool loops because prefill steps over the frontier — the
  same session grew 16 384 → 67 225 tokens with no continued checkpoint. That is
  exactly the bug #1392 fixes, so for agent use take both.
- **The maintainer published weights for this branch.** 
  [`antirez/qwen4-35b-a3b-gguf`](https://huggingface.co/antirez/qwen4-35b-a3b-gguf)
  holds one file, `Qwen4-35B-A3B-Q4_K-Routed-BF16.gguf`: **60.86 GiB** including
  the 38.15 GiB BF16 n-gram table, Q4_K routed gate/up/down in all 40 trunk
  layers and the MTP layer, everything else byte-for-byte BF16. Smaller than this
  PR's own Q8 (74.14 GiB), and tested by the maintainer on M5 Max, DGX Spark and
  Gorgon Halo.
- **Two holes in those instructions.** The README says to run from the
  "`qwen4-35b` branch", but no such branch exists on `antirez/ds4` — the branch
  with that name is **this PR's head, `m3ftwz:qwen4-35b`**. It also mentions
  `--ngrams-in-ram`, which exists neither in the PR head nor in `main`. So the
  official README points at this PR but describes a slightly different build, and
  whether this loader accepts the official Q4_K file is **unverified** (#1393 is
  the PR known to run it).

### Recommendation

**#1389 first**, plus **#1392** for the checkpoint gap the same reviewer found.
It is self-contained, ships a download target, was validated against llama.cpp
and by a second tester on an M5 Max 128 GB, and the bug that testing exposed is
fixed on the head. Then treat #1393 as an optional follow-up: port
`metal/qwen4.metal` + the `ds4_gpu.h`/`ds4_metal.m` hooks onto #1389 rather than
merging both. Do not merge both as-is.

Before spending the 60 GiB download, ask on the PR whether the official
`Qwen4-35B-A3B-Q4_K-Routed-BF16.gguf` loads and where `--ngrams-in-ram` went.

Trial record for the code/model-free gates: [pr-1389.md](pr-1389.md).

---

## 2. Target B — DS4.1 1017 with SSD streaming

### Tier 1 — fresh (`behind=0`), applies to M3 Max as written

#### #1321 — "seed the SSD expert cache from a routing hotlist"

**What it does.** `main` has the hotlist machinery, but the built-in table is
only consulted for `DS4_VARIANT_FLASH` and `DS4_VARIANT_PRO` — V4.1 is not in
that list, so a streamed 1017 starts with an entirely cold expert cache. The PR
adds a generated `ds4_streaming_hotlist_v41.inc` (a `{layer, expert}` table
ordered by preload priority, derived from a routing profile of the `ds41f-q2`
download, sized well beyond GLM's 4096-entry cap), includes it in `ds4.c`,
extends the variant dispatch with `DS4_VARIANT_FLASH41`, and adds
`gguf-tools/hotlist_to_inc.py` so the table can be regenerated from a profile.

**Why it matters here.** This is the only PR in the batch that attacks the thing
that actually hurts a streamed 341 GiB model on a 128 GB machine: the first
decode turns after a long prompt miss the cache and read experts from disk.
Preloading the hot set converts those misses into hits. It does not change math,
scheduling or memory layout — it changes which experts are already in RAM.

**How to judge it.** `gen_first_ms` and the first ~50 decode tokens with a purged
page cache, before vs after; steady-state decode should be flat. The table comes
from the reference `ds41f-q2` file, so your IQ2_XXS/Q2_K imatrix GGUF may route
differently — compare with and without `DS4_METAL_DISABLE_STREAMING_EXPERT_HOTLIST`
to see the real hit rate rather than assuming it.

1946/−2 (mostly the generated table).

#### #1383 — "pack DeepSeek V4.1 Metal candidate masks"

**What it does.** Stores the indexer's candidate mask one **bit** per candidate
block instead of one `float`, matching the existing compact carry encoding, and
lets carry operations copy packed mask rows directly instead of rewriting them
element by element. Rollback: `DS4_METAL_DISABLE_V41_PACKED_CANDIDATE_MASK`.

**Why it matters here.** Masks are per-layer and context-sized, so at your
`--ctx 262144` they are rewritten every step across 40 layers. Packing cuts that
traffic ~32× and makes the carry step a memcpy. It is a bandwidth/memory change,
not a scheduling one — no device gate, so it runs on an M3 Max.

7 files, +211/−63.

#### #1392 — "server: stop the prefill on continued KV frontiers"

**What it does.** Adds `ds4_kvstore_next_continued_frontier()`, which computes
the first continued-checkpoint frontier strictly between the current position
and the end of the coming prefill window, and makes prefill stop there so the
checkpoint is actually written.

**Why it matters here.** Today a chunked prefill can step over the interval
multiple and no continued checkpoint is stored, so after a restart or a long
idle the server re-prefills tokens it had already computed. At 262144 context on
a streamed model, re-prefill is the most expensive thing the machine does
(~80 t/s on this box, so minutes per 262k tokens). This PR is about making the
resume path exist rather than about steady-state speed.

3 files, +89/−2.

### Tier 2 — fresh, but gated on `ds4_gpu_device_name_contains("M3 Ultra")`

Inert on an M3 Max until the gate is widened. One of them is worse than that:

| PR | What it does | Applies to streamed 1017? |
|---|---|---|
| [#1385](https://github.com/antirez/ds4/pull/1385) +20/−3 | swaps V4.1's IQ2_XXS gate/up tile for the 32×32 fused template and Q2_K down for a `tail_cull` variant that skips MMA on empty half-tiles | **No** — the gate also requires `!g_ssd_streaming_mode`, i.e. resident prefill only. Our model cannot be resident, so widening the M3 Ultra check would still do nothing. |
| [#1384](https://github.com/antirez/ds4/pull/1384) +7/−2 | enables the existing 16-head indexed mixed-attention prefill kernel for V4.1 (`ratio` 1–2), so 16 heads share one staged KV selection instead of fewer heads per pass | yes, streaming included |
| [#1387](https://github.com/antirez/ds4/pull/1387) +108/−24 | keeps each indexer key fragment in registers across two groups of 8 queries (only when `n_rows >= 8192`) | yes — long-context prefill |
| [#1388](https://github.com/antirez/ds4/pull/1388) +96/−0 | causal top-512 block sort for 1024-entry threadgroups, carrying scores with their IDs and skipping padding checks | yes |

If you want to try any of these on a Max, the gate is a one-line change; expect
the Ultra-tuned tile shapes **not** to transfer, and measure rather than assume.
#1385 is the exception: skip it entirely for a streamed model.

### Tier 3 — stale (needs rebase) but genuinely absent from `main`

#### #1043 — Q4_K group-6 expert table on by default for V4.1 (351 behind)

**What it does.** `main` ships expert-table kernels sized for 384-expert models
(a 64×6 grouping) but requires `DS4_METAL_ENABLE_Q4_GROUP6_EXPERT_TABLE`. V4.1's
six Q4_K routed-expert layers (5120×2304, 6 of 384) currently fall back to the
generic `pair_swiglu` path. The PR changes the condition to
`(env || (expert_in_dim == 5120 && expert_mid_dim == 2304))`, so the table
engages for V4.1's exact routed shape and every other 384-expert model keeps it
opt-in. Author's note: +2.5% decode on M3 Ultra, greedy output identical.

**Status.** Not superseded: `main` still has the env-only condition at
`ds4_metal.m:42689` (prefill) and `:44956` (single-token decode), and both
regions still exist, so a rebase is plausible. The diff adds no streaming
exclusion, so it should engage under `--ssd-streaming` — verify, do not assume.

5/−1.

#### #1033 — opt-in slab residency for the expert cache (244 behind)

**What it does.** `main` already allocates the streaming expert cache as slabs
(`DS4_METAL_STREAMING_EXPERT_SLAB_MB`). This PR attaches those owned slabs to a
Metal **queue residency set** on macOS 15+, so the driver keeps them mapped
instead of evicting them between submissions; pressure relief detaches the set
until the cache rebuilds. Opt-in via `DS4_METAL_STREAMING_SLAB_RESIDENCY=1`,
plus `DS4_METAL_DISABLE_STREAMING_EXPERT_SLABS`. It also ships
`tests/test_metal_slab_residency.m` and `speed-bench/metal_slab_residency_bench.m`.

**Why it matters here.** The author's failure mode was a *multi-second* command
submission delay with large slabs on an M2 Ultra 192 GB (0.25 → 13 t/s). Our
cache budget is 80.6 GiB, in the same range where the cliff appeared.

**Status.** `slab_residency` appears nowhere in `main`, so nothing to un-do —
just a 244-commit rebase. Measure cold start *and* long-context decode, and
watch memory/swap, because this changes residency behaviour.

#### #1286 / #1290 / #1267 (244 behind)

- **#1286 / #1290** — reuse q8_0 / f16 weight rows for 2–8 activation rows:
  the small-batch decode paths (draft/verify) launch one threadgroup per row and
  re-read the same weight row per row; these keep `NR0` output rows per
  threadgroup. Real win only with speculation on. 393/3 and 920/9.
- **#1267** — four indexer rows per SIMD group instead of one row per
  threadgroup (276/5).

All three predate the last ~244 commits of indexer/decode rework; check for
duplicate work before rebasing.

### Skip — verified superseded or out of scope

| PR | Why |
|---|---|
| #1041 | **Already in `main`** ([trial](pr-1041.md)): queueing ships via #1034/#1261 plus `queued_head`; measured 17.37 vs 14.77 t/s for the rollback on this machine. |
| #1067 | `DS4_METAL_V41_DECODE_FLUSH_LAYERS` already exists in `main`. |
| #1042 | Same 351-commit vintage as #1041; `main` has `queued_head` and *reverted* a stronger pre-encode (`72ccf36`). |
| #830 / #832 | 572 / 354 behind; the indexer prefill series was reworked on `main`. |
| #1378 / #1379 | V4.1 DSpark speculation, batched across sessions / drafted from session history. Needs a DSpark support GGUF you do not have (only `DeepSeek-V4.1-Flash-Vision.gguf`). |
| #1382 | Recurrent depth with an R5-A@250 adapter (`DS4_V41_LOOP_ADAPTER`): new capability, not a speed win. |
| #1377 | Vulkan backend for **Qwen3.8** (not Qwen4), 18.8k lines. |
| #1374 | `ds4-eval` grading rule; the eval suite has no V4.1 cases. |

---

## 3. Suggested order

1. **#1321** — cold-start cache misses on our exact GGUF; no math change.
2. **#1389** — Qwen4 bring-up (new capability); needs a 74.14 GiB download.
3. **#1383**, **#1392** — small, independent, streaming-relevant.
4. **#1043** (rebase) → **#1033** (rebase) — the two with real throughput upside.
5. #1384/#1387/#1388 only if you want to widen the M3 Ultra gates and measure.

## 4. How each is measured

Everything here is based on current `main`, so no merge-base archaeology is
needed:

- **#1321**: purged page cache, compare first ~50 decode tokens + `gen_first_ms`,
  steady-state decode flat, then A/B with `DS4_METAL_DISABLE_STREAMING_EXPERT_HOTLIST`.
- **#1389 / #1393**: different model → no V4.1 logit gate. Use greedy token
  equality against `main` on fixed prompts, MTP on/off, and the PR's own
  llama.cpp comparison as sanity. Confirm `--mtp` helps on 128 GB before
  enabling it.
- **#1383**: logit identity at 2048/4096 plus a long-context (32k) memory/time
  delta; mask packing must not change selected blocks.
- **#1392**: kill and restart the server mid-prefill with a continued interval;
  check that a checkpoint lands at the frontier and the resume does not re-prefill.
- **#1043**: rebase, identity check, then in-build A/B with
  `DS4_METAL_DISABLE_Q4_GROUP6_EXPERT_TABLE`; confirm the table engages under
  `--ssd-streaming`.
- **#1033**: slab residency is a residency change — measure cold start,
  long-context decode, and memory/swap, not just tok/s.

## 5. Caveats

- Every "M3 Ultra" number was measured on a different memory configuration.
  Treat them as "this code path exists and mattered there", never as expected
  tok/s on a 40-core Max.
- The two Qwen4 PRs cannot coexist as-is; decide before spending time.
- Two of the four Ultra-gated PRs have extra conditions that make them irrelevant
  here regardless of device name (#1385 is resident-only), so read the full gate
  before widening it.
