# Handover — `sure-benchmark` invariant spec

> From: `sure-benchmark` owner agent · To: `sure-master` hub
> Date: 2026-11-30 · Status: spec written, **not hardened**
> Project: `<sure-benchmark checkout>`
> Brain: `sure-benchmark` (profile `long_term`, embed `lexical`)

## Mission (from the hub)

Write the invariant spec for the reproducible benchmark: what “measured” means,
how pins and failed trials are retained, what comparisons are forbidden, and how
a run is reproduced. Deliver `docs/INVARIANTS.md`, `spec/invariants.yaml`,
`docs/HANDOVER.md`, and a hub report. No commit/push, no new runs or tuning.

## Brain-first result

- `positronic_info({ dir: "<sure-benchmark checkout>" })` returned the
  brain `sure-benchmark`, profile `long_term`, embed `lexical`, version 0.1.0,
  engram v0.3.1.
- `positronic_recall(...)` and `positronic_query({ objects: true })` returned
  **0 results / 0 episodes**. The brain is initialized but empty.
- No `sure-master` brain was used.

## What I did (short)

1. Read the handover, the hub template, and the benchmark's public surface:
   `README.md`, `RESULTS.md`, `CHANGELOG.md`, `LICENSE.md`, `pins.json`,
   `prompt.txt`, `fixtures/`, `src/`, `providers/`, `arms/`, `test/`, `scripts/`,
   CI workflows and the raw result JSONs in `results/`.
2. Audited the claims against the code and artifacts; ran the hermetic suite
   (`npm test`, 10/10) and the pin check (`npm run verify:pins`, all declared
   pins match). These are not benchmark runs.
3. Wrote 24 atomic invariants (`BENCH-001`…`BENCH-024`) in Markdown and YAML,
   with a 15-item open register.
4. Recorded the real limits: only the genuinely enforced rules are marked
   `implemented`/`tested`; everything else is `specified`. No `hardened` claim.
5. Did not edit source, fixtures, pins, results or `.positronic/`; did not
   commit, push, rerun a benchmark or tune anything.

## Status summary

| Status | Count | Invariants |
|---|---:|---|
| `implemented` | 4 | `001`, `011`, `018`, `021` |
| `tested` | 5 | `004`, `008`, `017`, `019`, `023` |
| `specified` | 15 | `002`, `003`, `005`, `006`, `007`, `009`, `010`, `012`, `013`, `014`, `015`, `016`, `020`, `022`, `024` |
| `hardened` | 0 | — |

`implemented`/`tested` means a real code path or test exists, not that the whole
invariant is hardened. For example, `BENCH-011` passes its unit test but is not
called by the report path, and `BENCH-008` retains failures but the raw files
are not public.

## Enforced vs specified (evidence map)

**Actually enforced by code and/or test**

- `BENCH-001` exact npm pins / lockfiles: `package.json`, three lockfiles,
  `scripts/verify-pins.mjs`, CI. `verify:pins` passed on 2026-11-30.
- `BENCH-004` provider-reported tokens only: `src/metrics.mjs`,
  `test/harness.test.mjs` (“missing usage stays missing”). Missing usage becomes
  `null`; a token aggregate is suppressed.
- `BENCH-008` failed trials retained: `src/harness.mjs` catches errors and pushes
  every trial; the stub-arm test proves a failure is graded, not skipped.
- `BENCH-011` comparability guard: `assertComparable` rejects mode/provider/pins/
  fixture drift; unit-tested. **Caveat:** it is not invoked by
  `scripts/bench.mjs` or `renderMarkdown`.
- `BENCH-017` shared verifier: `src/verdict.mjs`, 8 checks, used by every arm;
  tests cover wrong state, collateral change and forged totals.
- `BENCH-018` dated citations: `pins.json` sources and `README.md` label
  primary/secondary/independent with dates. Manual review, no lint.
- `BENCH-019` synthetic fixture: `loadInvoice` requires `fixture: true` and 20
  rows; the fixture is fictional.
- `BENCH-021` dual licence: `LICENSE.md` and SPDX headers.
- `BENCH-023` selftest quarantine: mode stamp, Markdown warning, guard test.

**Specified but not fully enforced (the important ones)**

- `BENCH-002` exact runtime/model/API pins: `node: "22"` is not exact; the local
  model is an alias supplied by `BENCH_MODEL`; `verify-pins` skips `node`,
  `python` and `model` kinds, so `@shing.wong/sure-web-testing@0.2.0` is
  unverified.
- `BENCH-003` complete run identity: only `pinsDigest` and `fixtureDigest` are
  stored. Prompt (`a9edd372…`), verifier, harness, arms, tool contracts,
  lockfiles, temperature/max-tokens/max-turns and git commit are not bound.
- `BENCH-005` cache-aware tokens: no cache fields; OpenRouter cached tokens are
  not recorded.
- `BENCH-006` observed latency provenance: timing is direct, but the field is
  misnamed `providerLatencyMs` and has no `latencySource`. It is **not**
  provider-reported.
- `BENCH-007` cost: no cost field at all. Cost is neither measured nor quoted.
- `BENCH-009` fixed denominator: `trialsDeclared` is stored but never compared
  with executed trials; optional stopping is not blocked.
- `BENCH-010` append-only: timestamped new files only; `results/` is gitignored,
  there is no manifest/write-once guard, and millisecond filenames can collide.
- `BENCH-012` no cross-run/cross-workload comparison: documented, but the guard
  allows two separate reports with the same four keys and omits prompt/harness/
  model/config/environment.
- `BENCH-013` environment record: no environment object in any result JSON.
  `RESULTS.md` has a sanitised host profile for Run 2 only.
- `BENCH-014` durable artifact: published tables point at gitignored local JSON;
  no artifact hash is public.
- `BENCH-015` isolation: fresh arm and UUID session per trial, but no isolation
  test and sessions are never evicted.
- `BENCH-016` asymmetry disclosure: much is disclosed, but per-arm system
  prompts contain task-specific hints and there is no prompt/contract hash.
- `BENCH-020` secrets/PII: env-only credentials and an external gate, but no
  local scan; the Gemini key is placed in a query string and there is no
  redaction test.
- `BENCH-022` third-party notices: no consolidated notice file.
- `BENCH-024` minimum trials: default is 3 but 1 is allowed; no significance
  claim is enforced.

## Reproducibility audit

**What is reproducible today**

- Dependency versions: yes. Exact declarations, three committed lockfiles, and
  `npm run verify:pins` passes locally.
- Fixture content: yes. SHA-256
  `0b03f1be65887f9d4500b52fd8820949aa1fa73d2cf07a7766f73e6f953677e0`.
- Prompt content: it is unchanged across history and hashes to
  `a9edd3720404bceaecf396581383ddad9472f1a2dad717a587a5d77f4dbd9989`,
  but that hash is not in any result.
- Harness/arm behaviour: yes at the code level; `npm test` is 10/10.

**What is not reproducible from the repository alone**

- Run 1 (hosted Sonnet) records pins digest `bbb93c88…`, which is **not** the
  current `pins.json` (`2b018097…`). It resolves to historical commit `e081786`;
  Run 2’s `2b018097…` resolves to `b830334`. This mapping is not recorded in
  `RESULTS.md`.
- The raw measured JSON/Markdown files are gitignored (`git ls-files results`
  returns 0). The published tables cannot be checked against a committed
  artifact.
- No result records the prompt hash, harness commit, arm driver versions, tool
  contract text, lockfile hashes, provider adapter version, temperature,
  max-tokens, max-turns, or environment. Only `pinsDigest` and `fixtureDigest`
  are present.
- Run 2’s exact `BENCH_MODEL` value and endpoint are private by design; the model
  file SHA-256 and exact llama.cpp build are described in prose, not stored in
  the run record. This is **method-reproducible**, not bit-reproducible.
- The only CI path runs `selftest`, which is correct (no keys in CI) but does
  not prove the measured runs.

**Verdict:** the method is reproducible; the two published result sets are not
yet independently verifiable from the public repository. This is a real
evidence gap, not a documentation wording issue.

## Comparison rules (what the spec allows)

Allowed:

- arms **within one result record** with identical fixture, prompt, verifier,
  harness, pins, model, config and environment;
- median `[min,max]` over at least 3 trials per arm, with failures included in
  the denominator;
- arm mechanics versus arm mechanics, and observed provider-call latency versus
  observed provider-call latency, clearly labelled;
- context characters versus context characters, and tokens versus tokens, kept
  in separate columns.

Forbidden:

- Run 1 vs Run 2 (different models, hosts and pins digests);
- any comparison with Vercel/MarkTechPost/Kartikay Dhar figures (different
  workload, characters not tokens, no exact model match);
- characters converted to tokens or vice versa;
- arm mechanics presented as end-to-end latency, or wall clock minus model time;
- cross-workload, cross-fixture or cross-prompt tables;
- a re-run used to replace a failed trial in the same denominator;
- a selftest number quoted as a measurement;
- cost computed from a public price list and called measured.

## Open questions (full register in `spec/invariants.yaml`)

1. Where do the raw measured artifacts live permanently, and how are they
   content-addressed? (`OPEN-BENCH-002`, `014`)
2. Should Run 1 be republished under a recorded historical pin manifest, or
   withdrawn until a durable artifact exists? (`OPEN-BENCH-001`)
3. Is exact hardware reproduction a goal, or only method reproduction with a
   sanitised host profile? (`OPEN-BENCH-007`)
4. Can the local `BENCH_MODEL`/`BENCH_BASE_URL` be replaced by a committed
   model-file hash and server build without exposing private infrastructure?
   (`OPEN-BENCH-002`, `007`)
5. Should per-arm task hints in `providers/tool-contracts.mjs` be equalised, or
   simply disclosed and versioned? (`OPEN-BENCH-011`)
6. How should provider-side prompt caching be controlled or reported?
   (`OPEN-BENCH-005`)
7. Is the 0/3 schema-honesty failure publishable as a first-class artifact, or
   only described in prose? (`OPEN-BENCH-014`)
8. What is the minimum acceptable evidence for a `hardened` claim: a public raw
   artifact, a CI run link, or both? (`OPEN-BENCH-015`)

## Top 3 risks / gaps

1. **Published results are not independently reproducible.** The raw files are
   gitignored, Run 1’s pins digest no longer matches HEAD, and no result binds
   the prompt/harness/model/config/environment. A reader cannot recompute the
   published medians from the repo.
2. **The comparison and append-only guards are weaker than the prose.** The
   guide is tested but not called; it omits several identity dimensions and
   permits same-key separate runs. Results are new files, not write-once or
   manifest-backed, so “append-only” is a convention, not an invariant.
3. **Measurement provenance is mislabelled and incomplete.** Latency is
   harness-observed, not provider-reported, yet the field says
   `providerLatencyMs`; cost is absent; cache tokens are absent. The honesty
   rule for tokens is solid, but the other measured columns need the same
   provenance treatment.

## Files changed

| File | Change |
|---|---|
| `docs/INVARIANTS.md` | **new** — full invariant spec using the hub template |
| `spec/invariants.yaml` | **new** — 24 machine-readable invariants + 15 open items |
| `docs/HANDOVER.md` | **new** — this handover and audit report |

No source, fixture, pin, result, lockfile or `.positronic/` file was modified.
No commit or push was made. The pre-existing `.gitignore` modification
(`.positronic/` entry) was left untouched.
