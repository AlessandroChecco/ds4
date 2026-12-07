# Trial plan: apply an upstream PR and decide if it really helps

Companion to [DS41_M3_PR_SURVEY.md](DS41_M3_PR_SURVEY.md).
Target: **DeepSeek V4.1 Flash 1017, Metal, Apple M3**, one 128 GB machine using
SSD streaming. You supply the GGUF; nothing here downloads weights.

The goal is one decision per PR: **keep** (cherry-pick / carry), **investigate**,
or **reject** — backed by artifacts I can check without trusting the PR text.

---

## 0. TL;DR

```
Phase 0  freeze a baseline (binaries + hashes + logits + speed)      once
Phase 1  git fetch upstream pull/N/head -> branch pr/N
Phase 2  build gate                                                  ~3 min
Phase 3  correctness: model-free tests -> V4.1 layout -> logit identity
Phase 4  performance: in-build A/B if env switch, else interleaved cross-build
Phase 5  functional: server/agent/vision smoke (only for those PRs)
Phase 6  record row in the trial log, decide keep/investigate/reject
```

Acceptance (defaults, tune after calibration):

| Gate | Requirement |
|---|---|
| Build | `make` clean on `main` + PR |
| Correctness | full-vocabulary logits **bit-identical** at 2048/4096 ctx, unless the PR is an intentional numerics change |
| Speed | median `gen_tps` ≥ **+2%**, **≥4/5** paired runs favour the PR, `prefill_tps` ≥ **−2%** |
| Robustness | no new crash, no new `ds4_test` failure, memory ceiling respected |

---

## 1. What this repo can and cannot verify

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [docs/TESTING.md](docs/TESTING.md)
first: the project's own protocol is "two regression tracks, correctness and
speed, tested against the failure mode they can plausibly affect".

### 1.1 The important gap: no V4.1 reference vectors

`tests/test-vectors/` only holds **DeepSeek V4 Flash** fixtures
(`flash-0731/`, `flash-pre-0731/`, `flash-vision-exp/`) and GLM/OpenRouter
vectors. `tests/test-vectors/README.md` is explicit that a fixture from another
checkpoint makes the test **invalid, not a quality result**.

Consequences:

- `./ds4_test --logprob-vectors`, `--local-golden-vectors` and
  `gguf-tools/quality-testing/score_official` are **Flash-only**. Do not run
  them against the 1017 GGUF and read the output as quality.
- `ds4-eval` has zero V4.1 cases (`grep -c "deepseek41\|v41" ds4_eval*.c` → 0).
- There is therefore **no external ground truth** for V4.1 quality.

Replacement for V4.1: **self-consistency against your own baseline build**,
using full-vocabulary logit dumps. That proves a PR did not change what the
model computes; combined with the greedy-token evidence in the bench CSV it is
enough to separate "faster, same output" from "faster because it broke
something".

### 1.2 What is available (verified in this checkout at `b3f5018`)

| Tool | Needs GGUF? | Use for | Notes |
|---|---|---|---|
| `make ds4_test ds4_agent_test test-session-state` | no | baseline hygiene | fast |
| `./ds4_test --server` | no | server/prompt logic | best quick check for API changes |
| `./ds4_test --metal-kernels` | no | isolated Metal numerics | |
| `./ds4_test --ds41-render <level> '<json>'` | **no** | V4.1 chat-template rendering | model-free, `argc==4` |
| `make test-engram` | no | Engram read/unmap logic | `tests/test_engram` |
| `make test-ssd-cache` | no | SSD expert cache | `tests/test_ssd_cache` |
| `make test-deepseek41-metal` | no | V4.1 kernels (quant, indexer, …) | replaces the old "needs M5" failure |
| `make test-v41-indexer-score` | no | V4.1 indexer scoring | |
| `make test-metal-ssd-experts` / `test-metal-ssd-reuse` | no | streaming expert cache | |
| `make test-metal-session-batch` / `test-metal-command-memory` | no | batching, CB budget | |
| `./tests/test_deepseek41_gguf <gguf>` | **header only** | validate your GGUF layout | `-DDS4_NO_GPU`; no weights |
| `./ds4_test --long-context` | yes | fact recall at long ctx | uses `DS4_TEST_MODEL` |
| `./ds4_test --tool-call-quality` | yes | DSML tool calls | |
| `./ds4-bench ... --dump-frontier-logits-dir DIR` | yes | **cross-build bit identity** | one JSON per frontier |
| `gguf-tools/quality-testing/compare_frontier_logits.py` | no (reads dumps) | exits 0 only on full float32 identity | |
| `speed-bench/metal_decode_schedule_bench` | yes | **in-build A/B** with logit-identity assertion | ABBA/BAAB, needs env switch or split schedule |
| `speed-bench/metal_prefill_variant_bench` | yes | in-build prefill A/B | same guarantees |
| `speed-bench/session_concurrency_bench` | yes | multi-session engine cost | |
| `./ds4-bench ... --csv` | yes | prefill/gen t/s per frontier | the project's standard speed track |

Useful V4.1 facts for scripting: 40 layers, `n_embd` 5120, **`n_vocab` 129280**
(`DS4_SHAPE_FLASH41`). `--vocab 129280` is what the logit comparator wants.

---

## 2. Preconditions (GGUF handoff)

I will not download anything. Before the first trial, hand me a path and these
facts, and I write them into the trial log header:

1. **Absolute path** to the GGUF, on a **local APFS SSD** (Engram rows are
   `pread` per token, never resident — a network or external volume destroys
   every streaming measurement).
2. **Which recipe**: `ds41f-q2` (341 GiB / 152 GiB weights), `ds41f-q4`,
   `ds41f-mxfp4`, or a Q1 build if you use #1237. Different quants are not
   comparable; pick one for the whole campaign.
3. **`shasum -a 256`** of the file, plus `stat -f%z`.
4. **Free space** ≥ file size + the expert cache budget.
5. **Page-aligned Engram tables** — `./tests/test_deepseek41_gguf <path>`
   (`model_summary` pass) is the cheap confirmation; #1247 exists because a GGUF
   with smaller alignment can fail to unmap.
6. Machine facts: chip (`sysctl -n machdep.cpu.brand_string`), RAM, macOS build,
   whether on battery or AC.

Sanity-load once, without benchmarking:

```sh
./ds4 -m "$GGUF" --ssd-streaming --ctx 32768 --power 100 -p "hi" -n 8
```

`--power 100` is required by V4.1 (`README.md`), and getting it wrong is a known
way to see 0.1 tok/s: [#464](https://github.com/antirez/ds4/pull/464) exists
because the throttle accepted a sample that was already slow.

---

## 3. Phase 0 — freeze the baseline (once per campaign)

Everything later is a comparison against this.

```sh
cd ~/bin/ds4exp
git fetch upstream main

# baseline lives in its own worktree (see the note below)
git worktree add ~/bin/ds4exp/work/base-tree upstream/main
cd ~/bin/ds4exp/work/base-tree
make -j"$(sysctl -n hw.ncpu)" && make ds4_test ds4_agent_test

# provenance
git rev-parse HEAD > ~/bin/ds4exp/work/base/commit.txt
shasum -a 256 ds4 ds4-server ds4-agent ds4-bench ds4-eval ds4_test \
  ds4_metal.m ds4.c metal/*.metal > ~/bin/ds4exp/work/base/sha256.txt
```

**Build the baseline in its own worktree, and run each arm from its own tree.**
`ds4_metal.m` loads kernels at runtime from *relative* paths
(`metal/dense.metal`, `metal/dsv41.metal`, …, overridable via
`DS4_METAL_*_SOURCE`). A baseline binary executed from the PR tree would
silently compile the PR's shaders, and the "baseline" would stop being one.

Everything in Phase 0 below runs **inside `~/bin/ds4exp/work/base-tree`**, and later
arms alternate `cd ~/bin/ds4exp/work/base-tree` ↔ `cd <PR tree>`.
Keep that tree untouched for the whole campaign: a rebuilt baseline is a
different baseline.

Baseline artifacts to record:

```sh
export GGUF=/path/to/gguf/DeepSeek-V4.1-Flash-1017-IQ2_XXS-Q2_K-imatrix.gguf
export DS4_TEST_MODEL="$GGUF"

# model-free suite (record pass/fail counts, not just exit status)
make ds4_test ds4_agent_test test-session-state test-engram test-ssd-cache
./ds4_test --server                     | tee ~/bin/ds4exp/work/base/server.txt
make test-deepseek41-metal              | tee ~/bin/ds4exp/work/base/ds41metal.txt
make test-v41-indexer-score             | tee ~/bin/ds4exp/work/base/indexer.txt
make test-metal-ssd-experts test-metal-ssd-reuse | tee ~/bin/ds4exp/work/base/ssd.txt
./tests/test_deepseek41_gguf "$GGUF"    | tee ~/bin/ds4exp/work/base/layout.txt

# logit identity reference at two small frontiers
./ds4-bench -m "$GGUF" --prompt-file speed-bench/promessi_sposi.txt \
  --ctx-start 2048 --ctx-max 4096 --step-incr 2048 --gen-tokens 16 \
  --ssd-streaming --power 100 \
  --dump-frontier-logits-dir ~/bin/ds4exp/work/base/logits | tee ~/bin/ds4exp/work/base/bench.txt

# speed calibration: baseline vs itself, twice (this defines the noise floor)
for i in 1 2; do
  ./ds4-bench -m "$GGUF" --prompt-file speed-bench/promessi_sposi.txt \
    --ctx-start 2048 --ctx-max 8192 --step-incr 2048 --gen-tokens 128 \
    --ssd-streaming --power 100 --csv ~/bin/ds4exp/work/base/calib-$i.csv
done
```

`--gen-tokens 16` for the logit run keeps it cheap; logits are dumped **per
frontier**, so 2048 and 4096 are enough for an identity gate.

From `calib-1` vs `calib-2`, per frontier, compute the spread of `gen_tps` and
`prefill_tps`. That spread **is** the noise floor; write it in
`~/bin/ds4exp/work/noise.txt`. Typical streaming runs are far noisier than resident
ones, so expect a few percent and set the +2% bar from the data, not from habit.

---

## 4. Phase 1 — intake a PR

```sh
cd ~/bin/ds4exp
git fetch upstream pull/N/head:pr/N
git branch -f trial/N pr/N          # never work on main
git checkout trial/N
git log --oneline -1
```

Rules:

- **Stacks**: take them in order. From the survey: `#1042→#1041`,
  `#830→#831→#832`, `#1282→#1279`, `#1283→#1089`, `#849→#848`,
  `#243→#258`. Test each step, or test the top of the stack and say so.
- **Merged already**: skip. `#1073`, `#1261`, `#1262`, `#1034`, `#755`, `#1127`,
  `#264`, `#1135`, `#578`, `#91`, `#707`, `#1245`, `#150`, `#232`, `#367`,
  `#358` are in `b3f5018`.
- **Superseded already**: an *open* PR can still be dead code — `main` may have
  implemented the same idea, better. Check before spending benchmark time:

  ```sh
  git merge-base upstream/main <pr-head>                    # the PR's real base
  git log upstream/main -S "<symbol the PR introduces>" -- ds4.c
  git show upstream/main:ds4.c | grep -n "<touched region>"
  ```

  Trial #1041 burned an hour of wrong conclusions before this check.
- **Comparison base**: build the control at the PR's **merge-base**, not at
  current `main`. A PR based N commits back differs from `main` for reasons
  that have nothing to do with the PR — #1041 was 351 commits behind and
  produced a fake 2.37 logit drift, which looked exactly like a correctness
  bug. Compare against `main` only after rebasing the PR onto it.
- **Conflicts**: if the PR is more than a few hundred commits old, note the
  rebase cost and the files it touches before spending a day on it. A 200k-line
  diff (#1090) or a 277k-line diff (#652) is a review problem first.
- **Rollback switch**: grep the diff for `DS4_`. A PR that ships an
  `DS4_...DISABLE_...` path unlocks the strongest test protocol (§7, P1).

```sh
git diff main -- . | grep -nE "getenv\(\"DS4_" | head
```

---

## 5. Phase 2 — build gate

```sh
make clean && make -j"$(sysctl -n hw.ncpu)" 2>&1 | tee ~/bin/ds4exp/work/build-N.log
```

Fail here = stop, record "does not build on arm64 macOS", move on. Also worth
one line: does `make cpu` still build? (CPU is a reference path, but a PR that
breaks it usually broke shared code.)

---

## 6. Phase 3 — correctness gates

Run in this order; each is cheaper than the next.

**C0. Model-free unit tests** — same commands as Phase 0, diff the pass/fail
counts against `base/`. A PR that only changes a Metal kernel must not change
`--server` results.

**C1. Targeted model-free tests** — pick by touched code, not by tier:

| PR touches | Run |
|---|---|
| `ds4_engram.c`, Engram reads | `make test-engram` |
| `ds4_ssd.c`, expert cache | `make test-ssd-cache`, `make test-metal-ssd-experts test-metal-ssd-reuse` |
| V4.1 kernels / indexer | `make test-deepseek41-metal test-v41-indexer-score` |
| attention/KV/compressor | `make test-metal-session-batch test-metal-command-memory`, `./ds4_test --metal-kernels` |
| chat template, server | `./ds4_test --server`, `./ds4_test --ds41-render 75 '{"messages":[{"role":"user","content":"hi"}]}'` |
| loader / quant / GGUF | `./tests/test_deepseek41_gguf "$GGUF"`, `make test-deepseek41-gguf` |

**C2. V4.1 layout still loads** — `./tests/test_deepseek41_gguf "$GGUF"` prints
`V4.1 complete model layout: PASS`. This catches loader PRs that pass their own
fixture but reject your checkpoint (the failure class behind
[#1225](https://github.com/antirez/ds4/pull/1225),
[#1299](https://github.com/antirez/ds4/pull/1299),
[#1263](https://github.com/antirez/ds4/pull/1263)).

**C3. Logit identity (the real gate)**

```sh
./ds4-bench -m "$GGUF" --prompt-file speed-bench/promessi_sposi.txt \
  --ctx-start 2048 --ctx-max 4096 --step-incr 2048 --gen-tokens 16 \
  --ssd-streaming --power 100 \
  --dump-frontier-logits-dir ~/bin/ds4exp/work/pr-N/logits

python3 gguf-tools/quality-testing/compare_frontier_logits.py \
  ~/bin/ds4exp/work/base/logits ~/bin/ds4exp/work/pr-N/logits \
  --frontiers 2048 4096 --ctx 4096 \
  --model "$GGUF" --backend metal --quality false --quant-bits 2 --vocab 129280 \
  --output ~/bin/ds4exp/work/pr-N/frontiers.json
```

**Compare against the merge-base build, not against `main`** (see Phase 1).
A stale PR compared to `main` fails this gate for reasons unrelated to its code.

Exit 0 means every float32 logit matched bit for bit. Exit 1 prints
`identical` / `drift` / `invalid` with full-vector hashes and max abs delta —
that JSON is the artifact to keep. The tool keeps the writer's nine-significant-
digit format and signed zero; matching argmax is explicitly **not** enough
(docs record a case with identical argmax and max |Δ| 7.45).

When C3 legitimately fails: PRs whose *purpose* is a numerics change
([#1044](https://github.com/antirez/ds4/pull/1044) softplus,
[#1234](https://github.com/antirez/ds4/pull/1234) exact divisions,
[#1272](https://github.com/antirez/ds4/pull/1272) suffix parity). Then the gate
becomes: (a) the PR's own kernel test passes, (b) drift is confined to the
claimed path, (c) greedy tokens agree over a long run, (d) record the delta in
the log so a later PR is not blamed for it.

**C4. Long context / tool calls** (model-backed, slow — shortlist only)

```sh
./ds4_test --long-context
./ds4_test --tool-call-quality
```

Both read `DS4_TEST_MODEL`. They were written for Flash; if the V4.1 run
reports a template/checkpoint mismatch, record it as "not applicable", do not
count it as a failure — but do not silently drop it either.

---

## 7. Phase 4 — performance gates

Three protocols, strongest first. Use the strongest the PR allows.

### P1 — In-build A/B (best, no rebuild noise)

Only possible when the PR is reachable through an env switch or a schedule
split. `speed-bench/metal_decode_schedule_bench` runs one engine, two variants,
ABBA/BAAB ordering, poisons host logit buffers, and **aborts unless every
full-vocabulary logit row is bit-identical** — correctness and speed in one run:

```sh
make metal-decode-schedule-bench
./speed-bench/metal_decode_schedule_bench \
  -m "$GGUF" --ssd-streaming \
  --prompt-file speed-bench/promessi_sposi.txt --prefix-tokens 2048 \
  --ctx 8257 --tokens 512 --include-selection \
  --candidate-env DS4_METAL_DISABLE_V41_STREAM_DECODE_QUEUE
```

That specific env var is the documented V4.1 rollback arm
([speed-bench/README.md](speed-bench/README.md),
[speed-bench/v41_decode_queue_m2_ultra.md](speed-bench/v41_decode_queue_m2_ultra.md)).
For a new PR, substitute the `DS4_...` name it introduces. Prefill analogue:
`make metal-prefill-variant-bench` with `--candidate-env` / `--candidate-value`.

### P2 — Interleaved cross-build (works for any PR)

Two binaries, alternating, same model, same settings, five pairs:

```sh
run() {  # $1 = tag, $2 = source tree to run from
  ( cd "$2" && ./ds4-bench -m "$GGUF" \
      --prompt-file speed-bench/promessi_sposi.txt \
      --ctx-start 2048 --ctx-max 8192 --step-incr 2048 --gen-tokens 128 \
      --ssd-streaming --power 100 --csv "~/bin/ds4exp/work/pr-N/$1.csv" )
}
for i in 1 2 3 4 5; do
  if [ $((i % 2)) -eq 1 ]; then run "base-$i" ~/bin/ds4exp/work/base-tree; run "pr-$i" ~/bin/ds4exp
  else run "pr-$i" ~/bin/ds4exp; run "base-$i" ~/bin/ds4exp/work/base-tree; fi
done
```

Alternating order is not ceremony: it cancels SSD/page-cache and thermal drift,
which on a 341 GiB streamed model is bigger than most PR effects.

### P3 — Full sweep (shortlist only)

The project's standard track, for PRs that survive P1/P2 and will be carried:

```sh
./ds4-bench -m "$GGUF" --prompt-file speed-bench/promessi_sposi.txt \
  --ctx-start 2048 --ctx-max 32768 --step-incr 2048 --gen-tokens 128 \
  --ssd-streaming --power 100 --csv ~/bin/ds4exp/work/pr-N/full.csv
python3 speed-bench/plot_speed.py ~/bin/ds4exp/work/pr-N/full.csv --title "V4.1 1017 streamed"
```

### Streaming-specific hygiene

- Fix `--ssd-streaming-cache-experts` across arms, or leave it automatic in both
  and say so. A changed cache budget is a changed experiment.
- Separate **cold** and **warm** results (`--ssd-streaming-cold`). The first
  frontier after a fresh page cache is not a decode measurement.
- On a 341 GiB model the bench cannot snapshot-restore; it falls back to prefix
  replay, and [docs/PERFORMANCE.md](docs/PERFORMANCE.md) warns **not** to read
  replay time as continued-prefill speed. Prefer many small frontiers over few
  large ones, and prefer P1 for decode claims.
- Optional: `sudo purge` between arms to reset the unified buffer cache. Slow,
  but it removes the largest confounder. Record whether you did it.
- AC power, `--power 100`, no other GPU work, and note thermal throttling if the
  machine is warm.

### Acceptance rule

From `calib-1`/`calib-2` take σ per frontier. Then per PR:

```
keep        : median Δgen ≥ +2%  and ≥4/5 pairs favour PR  and Δprefill ≥ −2%
              and C3 identical (or documented numerics change)
investigate : 0 < median Δgen < +2%, or win rate 3/5, or big prefill/decode trade
reject      : median Δgen ≤ 0 with ≥4/5 losses, any crash, any unexplained drift
```

Report **both** `prefill_tps` and `gen_tps`. Several survey PRs trade one for the
other (e.g. `#850` scales the prefill chunk, `#1279`/`#1282` halve KV memory at
the cost of a pack step); a single number hides that.

---

## 8. Phase 5 — functional gates

Only for PRs that change the surface, and these are cheap:

**Server** (`ds4_server.c`)

```sh
./ds4-server -m "$GGUF" --ssd-streaming --ctx 32768 --power 100 --port 8099 &
curl -s localhost:8099/v1/models | head
curl -s localhost:8099/v1/chat/completions -H 'content-type: application/json' \
  -d '{"model":"x","messages":[{"role":"user","content":"reply with OK"}],"max_tokens":8}'
./ds4_test --server
kill %1
```

Add a tool-calling round trip and one image request for vision PRs, one
`thinking` run for reasoning PRs, and `speed-bench/session_concurrency_bench`
if the PR claims batching.

**Agent** (`ds4_agent.c`): `./ds4_agent_test`, `tests/ds4_agent_terminal_test.py`,
`tests/test_agent_compaction.py`, plus one interactive turn.

**Vision**: `tests/test_deepseek4_vision_image` and `tests/test_image_decode`
(both built by `make test`, model-free), plus the server image path; V4.1 vision
is Metal-only, so nothing here applies to CPU/CUDA.

---

## 9. Per-tier recipe (maps to the survey)

| Survey tier | Mandatory gates | Skip |
|---|---|---|
| A DS4.1 decode/prefill | C0, C1, C3, **P1 or P2** | full sweep |
| B streaming / Engram | C1 (`test-engram`, `test-ssd-cache`, `test-metal-ssd-*`), C2, **P2 cold+warm** | logits at large ctx (too slow) |
| C generic Metal speed | C0, C1 (kernel tests), C3, P1/P2 | — |
| D KV cache / long ctx | C1 session tests, C3 at a **large** frontier, C4, memory before/after | decode micro-bench |
| E loader / quant / download | **C2**, C3 identity for the *same* GGUF, one short generation | perf gates |
| F vision | vision unit tests, server image smoke, C3 if `ds4_metal.m` moved | perf gates |
| G server / API | C0 `--server`, S1 smoke, concurrency if claimed | decode perf |
| H agent / CLI | `ds4_agent_test`, terminal test, one TUI turn | perf gates |
| I tokenizer / kvstore / speculation | C1 unit tests, C3 identity, greedy-token agreement | — |

Note on I: speculation PRs (MTP, n-gram, suffix) must show **plain decode** did
not regress — the survey's own caveat, and `docs/PERFORMANCE.md` says the same:
a faster drafter can still be slower than ordinary decoding on unpredictable
prompts.

---

## 10. Phase 6 — record and decide

One row per PR, appended to `plans/trial-log.tsv` (or any file you prefer):

```
pr  date  commit  quant  ctx  gen_base  gen_pr  dgen%  pref_base  pref_pr  dpref%  win  logits  tests  verdict  note
```

`verdict` ∈ {keep, investigate, reject, blocked}. `note` carries the reason a
number is not comparable (different ctx, cold cache, PGAS, drift on purpose).

A PR only gets `keep` with **all** of: build, C3 (or documented drift), speed
rule, no new test failures. Everything else stays `investigate` — which is not a
failure, it is the honest state for most of the 275 PRs.

---

## 11. Cost per PR (rough, on a 341 GiB streamed model)

| Step | Time |
|---|---|
| fetch + build | 3–6 min |
| model-free tests | 2–5 min |
| layout + short generation | 3–5 min |
| logit identity (2048/4096) | 5–10 min (dominated by prefill at ~tens of t/s) |
| P2 five pairs at 2048→8192 | 30–60 min |
| P1 in-build A/B (512 tokens) | 10–20 min |
| C4 long context + tool calls | 10–20 min |

Budget a day for a first real PR: the campaign calibration is the expensive part,
and every later PR is cheaper because the baseline is frozen.

---

## 12. Pitfalls I expect to hit

1. **Numbers do not transfer.** Most surveyed PRs report **M3 Ultra 512 GB
   resident**; your machine is streamed and memory-bound. Use their claim only
   to decide what to try, never as an expected result (#1067's +45% and
   #1033's 0.25→13 tok/s are the clearest examples).
2. **"Bit-exact" is a claim, not a fact.** #1178's author publicly retracted an
   earlier bit-identical statement. C3 is the check.
3. **Intentional drift looks like a bug.** #1044/#1234/#1272 change numerics on
   purpose; the gate must be read as "drift is the fix", not "drift = reject".
4. **Page cache is the biggest liar in streaming benchmarks.** Cold/warm split,
   alternating order, `sudo purge` if in doubt.
5. **Snapshot replay is not prefill speed** on a model that does not fit.
6. **`--power` mismatch** silently destroys decode (0.1 tok/s class), and V4.1
   requires `--power 100`.
7. **Stacked PRs**: testing #1042 without #1041 measures a broken state.
8. **Shaders come from the CWD, not the binary.** Running a baseline binary from
   the PR tree silently uses the PR's `metal/*.metal`. Easy way to produce a
   meaningless A/B — and it means startup includes shader compilation, so warm
   up before timing.
9. **Old PRs rot**: 890 PRs over a long history means most open ones conflict.
   Record rebase cost as part of the trial, before the benchmark time.
10. **`/tmp` is a symlink on macOS.** `ds4_agent_test` asserts the shell-reported
    cwd appears in tool output; running from `/tmp/...` gives 2 spurious failures
    (`/tmp` vs `/private/tmp`). Keep the campaign under a real path.
11. **`--dump-frontier-logits-dir` does not create its directory** — `mkdir -p` first.
12. **`ds4-bench` requires `--ctx-alloc > ctx-max + gen-tokens`.** Omit it and the
    default is `ctx-max + gen-tokens + 1`; pass that exact number as the
    comparator's `--ctx`.
13. **Do not gate on `--logprob-vectors` or `score_official` for V4.1.** Wrong
   checkpoint = invalid test, and a passing line would be meaningless.

---

## 13. Cheat sheet

```sh
# --- baseline
git worktree add ~/bin/ds4exp/work/base-tree upstream/main
cd ~/bin/ds4exp/work/base-tree && make -j$(sysctl -n hw.ncpu) && make ds4_test ds4_agent_test

# --- take a PR
git fetch upstream pull/N/head:pr/N && git checkout -B trial/N pr/N
make clean && make -j$(sysctl -n hw.ncpu)

# --- correctness
make ds4_test ds4_agent_test test-session-state test-engram test-ssd-cache
./ds4_test --server
./ds4_test --ds41-render 75 '{"messages":[{"role":"user","content":"hi"}]}'
make test-deepseek41-metal test-v41-indexer-score test-metal-ssd-experts
./tests/test_deepseek41_gguf "$GGUF"

# --- equivalence
./ds4-bench -m "$GGUF" --ssd-streaming --power 100 \
  --prompt-file speed-bench/promessi_sposi.txt \
  --ctx-start 2048 --ctx-max 4096 --step-incr 2048 --gen-tokens 16 \
  --dump-frontier-logits-dir ~/bin/ds4exp/work/pr-N/logits
python3 gguf-tools/quality-testing/compare_frontier_logits.py \
  ~/bin/ds4exp/work/base/logits ~/bin/ds4exp/work/pr-N/logits \
  --frontiers 2048 4096 --ctx 4096 --model "$GGUF" --backend metal \
  --quality false --quant-bits 2 --vocab 129280 \
  --output ~/bin/ds4exp/work/pr-N/frontiers.json

# --- speed
make metal-decode-schedule-bench        # in-build A/B, asserts bit identity
./speed-bench/metal_decode_schedule_bench -m "$GGUF" --ssd-streaming \
  --prompt-file speed-bench/promessi_sposi.txt --prefix-tokens 2048 \
  --ctx 8257 --tokens 512 --include-selection --candidate-env DS4_...

./ds4-bench -m "$GGUF" --ssd-streaming --power 100 \
  --prompt-file speed-bench/promessi_sposi.txt \
  --ctx-start 2048 --ctx-max 8192 --step-incr 2048 --gen-tokens 128 \
  --csv ~/bin/ds4exp/work/pr-N/run.csv

# --- functional
./ds4-server -m "$GGUF" --ssd-streaming --ctx 32768 --power 100 --port 8099
./ds4_agent_test && python3 tests/ds4_agent_terminal_test.py
```

---

## Appendix A — minimal A/B driver

Not committed as a script yet; paste into `speed-bench/pr_ab.sh` when the GGUF
path is fixed. It runs P2 and prints the median per arm.

```sh
#!/bin/sh
# usage: pr_ab.sh GGUF PRDIR BASEBIN N
set -eu
GGUF=$1; PRDIR=$2; BASE=$3; N=${4:-5}
OUT=~/bin/ds4exp/work/ab; mkdir -p "$OUT"
run() {
  "$2" -m "$GGUF" --ssd-streaming --power 100 \
    --prompt-file speed-bench/promessi_sposi.txt \
    --ctx-start 2048 --ctx-max 8192 --step-incr 2048 --gen-tokens 128 \
    --csv "$OUT/$1.csv" >/dev/null 2>&1
}
i=1
while [ "$i" -le "$N" ]; do
  case $((i % 2)) in
    1) run "base-$i" "$BASE/ds4-bench"; run "pr-$i" "$PRDIR/ds4-bench" ;;
    0) run "pr-$i" "$PRDIR/ds4-bench"; run "base-$i" "$BASE/ds4-bench" ;;
  esac
  i=$((i + 1))
done
awk -F, 'FNR>1 && $3=="2048"{print FILENAME, $6, $9}' "$OUT"/*.csv
```

## Appendix B — trial log template

`plans/trial-log.tsv` holds the running log and `plans/pr-NNNN.md` one report per
PR; `plans/pr-1041.md` is the worked example.


```
# trial log — DeepSeek V4.1 Flash 1017, M3 Max 128 GB, ds41f-q2, streamed
# baseline: b3f5018 in ~/bin/ds4exp/work/base-tree, sha256 in base/sha256.txt
# noise floor (baseline vs baseline): gen σ=?, prefill σ=?  (see base/calib-*.csv)

pr     commit   gates              gen_base  gen_pr  dgen%  prefill d%  logits      verdict
1041   <sha>    C0 C1 C3 P1        ?         ?       ?      ?           identical   keep
1043   <sha>    C0 C1 C3 P1        ...
```

---

Nothing in this plan downloads weights, and Phase 0–2 run without a model at
all. The first thing that needs your GGUF is the `test_deepseek41_gguf <path>`
layout check — everything before it is model-free.
