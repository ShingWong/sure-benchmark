# sure-benchmark — invariant spec

> Status: **specified** (not hardened) · Owner: `sure-benchmark` owner agent · Version: `0.1.0` · License: `AGPL-3.0-or-later OR LicenseRef-Commercial`
> Depends on: `@shing.wong/sure-state@0.1.10`, `sure-factor@0.6.2`, `sure-gentic@0.1.2`, `@ui-sdk/react@0.1.0-beta.1`, Playwright `1.62.0`, external model providers
> Consumers: `sure-master` hub, `README.md`, `RESULTS.md`, CI, downstream reviewers
> Brain: `sure-benchmark` (`positronic_* --dir <sure-benchmark checkout>`)

## 1. Purpose

`sure-benchmark` measures one fictional billing-reconciliation task across four
agent interfaces (contract state, DOM/ARIA, component bridge, query-first
bridge). Its only job is to produce **honest, reproducible, within-run
comparisons** of turns, tool calls, exact context characters, provider-reported
token usage, observed latency, arm mechanics and correctness. A number is
publishable only when its complete input identity, its failures and its
environment are recorded and a reader can rerun the same pinned workload
without guessing.

## 2. Non-goals

This part must never become:

- a universal leaderboard, model ranking or “SOTA” claim;
- a cross-run or cross-workload comparison surface (`Run 1` vs `Run 2`, this
  task vs Vercel's settings task, characters converted to tokens);
- a source of estimated tokens, estimated latency, or price-table-derived cost
  presented as measurement;
- a cleaned-up results table that drops failed, aborted or timed-out trials;
- a mutable document where a rerun edits an earlier result;
- a home for real customer data, PII, PHI, credentials, private hostnames,
  internal paths or endpoints;
- an optimisation target for one arm (no arm-specific success criterion, no
  hidden prompt hint that is not disclosed and versioned);
- a publisher of `mode: "selftest"` numbers as measurements;
- a statistical-significance claim from three deterministic trials.

## 3. Owned state / forbidden state

| State | Owner | Notes |
|---|---|---|
| `pins.json` (pin manifest) | this part | single source of truth for versions, models, sources |
| `prompt.txt`, `fixtures/invoice.json` | this part | workload identity; content hashes must be in the run record |
| `src/verdict.mjs` (8 checks) | this part | the **only** success criterion |
| `providers/tool-contracts.mjs` | this part | per-arm call syntax and stop condition; versioned |
| result JSON + Markdown pairs | this part | immutable run artifacts |
| run manifest / identity digest | this part (missing today) | must bind all inputs to one run id |
| model weights, provider service | external provider | pinned by id/revision/hash, never embedded |
| exact host inventory and endpoint | private owner record | public record is sanitised only |
| security scan | `sure-ci-gate` workflow | external, pinned by SHA |

Forbidden state:

- edited historical results, deleted failures, or a retried trial that changes
  the denominator;
- API keys, tokens, cookies, private URLs, hostnames, filesystem paths or
  customer records in results, fixtures, logs or commits;
- estimated values in `usage`, `providerLatencyMs`, `durationMs` or a `cost`
  field;
- an aggregate that merges two runs, two models, two fixtures or two prompts;
- an arm-defined pass/fail rule outside `src/verdict.mjs`;
- shared mutable session/cache state between trials or arms.

## 4. Public contracts

### 4.1 Result record (`schemaVersion: 1`)

Current fields: `mode`, `provider`, `providerMode`, `generatedAt`, `workload`
(`invoice_id`, `version`, `fixtureDigest`), `pinsDigest`, `trialsDeclared`,
`trials[]`. Each trial has `trial`, `arm`, `stub`, `committed`, `verdict`,
`turns`, `toolCalls`, `contextChars`, `providerLatencyMs`, `armMechanicsMs`,
`usage` (`promptTokens`, `completionTokens`), `durationMs`, `stoppedBy`,
`error`, `trace[]`.

The contract is **incomplete for reproducibility** until the run-identity
fields in `BENCH-003` exist. Additive fields are compatible; removing,
renaming or reinterpreting a field requires `schemaVersion: 2`.

### 4.2 Pin manifest (`schemaVersion: 1`)

`packages` maps an exact name to an exact `version`, `kind` and `source`;
`sources` lists external citations with `id`, `type` (`primary`, `secondary`,
`independent`), `date` and `url`. No carets, ranges, `latest`, floating tags or
environment-selected model ids.

### 4.3 Comparison contract

- `assertComparable(reports)` is a **necessary** preflight, not permission to
  publish a cross-run comparison. It currently checks `mode`, `provider`,
  `pinsDigest` and `workload.fixtureDigest`.
- The only publishable comparison is between arms **inside one result record**
  whose complete run identity (`BENCH-003`) is identical by construction.
- A comparison across two result records is allowed only as a labelled
  **replication check** with identical full identity and must not be presented
  as a headline result.

### 4.4 Error taxonomy

| Code | Meaning | Required behaviour |
|---|---|---|
| `PIN_DRIFT` | manifest/installed/committed pin mismatch | refuse to start; no result written |
| `RUN_IDENTITY_INCOMPLETE` | any number-affecting input lacks a digest | refuse to publish |
| `NOT_COMPARABLE` | runs differ on any identity dimension | refuse comparison; keep both artifacts |
| `USAGE_MISSING` | provider omitted token usage | record `null`; suppress token aggregate |
| `TRIAL_FAILED` | error, timeout, max-turns or failed check | retain trial with error and verdict |
| `FIXTURE_DRIFT` | fixture schema/content differs from pin | refuse to start |
| `SECRET_LEAK` | credential/PII/private host detected | block publication; rotate if real |
| `IMMUTABLE_VIOLATION` | attempt to edit/overwrite a result | refuse; create a new run |
| `PROVIDER_ERROR` | HTTP/transport/parse failure | failed trial, never a free/zero call |
| `ENV_MISSING` | required model/key/endpoint absent | refuse to start; never default silently |

### 4.5 Citation contract

Every external figure carries `type`, `date`, `title`, `url` and is introduced
as context, not as this project's measurement. Primary, secondary and
independent sources are labelled separately.

### 4.6 Versioning

- `schemaVersion` increments on any breaking result-shape change.
- A pin, prompt, fixture, verifier or tool-contract change creates a **new**
  run identity; it never edits an existing run.
- Historical pin digests must resolve to a committed manifest snapshot, not
  only to a filename that later changed.

### 4.7 Reproduction contract

A run is reproducible only when all of the following are available; if any is
missing, the result is labelled **not independently reproducible**.

1. **Commit and identity.** Check out the harness commit recorded in the run
   identity. Verify `pinsDigest` against the committed `pins.json` and every
   package/lockfile hash recorded in the identity.
2. **Install and build.** `npm ci`; `npm ci && npm run build` in `arms/dom`;
   `npm ci && npm run build` in `arms/ui-sdk`; `npx playwright install
   chromium`. No caret, range or `latest` is substituted.
3. **Workload.** Confirm `prompt.txt` and `fixtures/invoice.json` match their
   recorded SHA-256 values. Load the fixture; it must be `fixture: true` with
   20 rows and the seeded fault `LI-9914`.
4. **Environment.** Supply the provider key only through the environment.
   Supply `BENCH_MODEL` as the exact recorded model id; for a local server also
   supply `BENCH_BASE_URL` and verify the recorded model-file SHA-256 and
   llama.cpp build/commit. No private address is stored in the repository.
5. **Execute.** Start `node arms/server.mjs` (127.0.0.1 only) and run the
   recorded command, for example:

   ```bash
   npm run bench -- --mode=measured --arm=all --adapter=sure-state \
     --provider="$PWD/providers/openrouter.mjs" --trials=3 --max-turns=10
   ```

6. **Verify, do not “fix”.** The new run must have the same identity digest,
   declared denominator and arm set as the published run. Compare only within
   the new run. If identity differs, it is a new run, not a reproduction.
7. **Accept or reject.** Accept the reproduction only if the raw artifact hash
   matches, or if the differences are limited to non-deterministic provider
   outputs and are reported as a replication, not as an edit. Never overwrite
   the published artifact.

For the two 2026-11-27 measured runs, steps 1–3 are partially satisfiable, but
step 6 is not: the raw artifacts are gitignored, Run 1's digest does not match
HEAD, and no result binds prompt/harness/environment. They are currently
method-reproducible, not independently verifiable.


## 5. Invariants

| ID | Statement | Type | Enforcement | Evidence | Status |
|---|---|---|---|---|---|
| `BENCH-001` | Every npm dependency used by a run is declared at an exact version and installed from a committed lockfile; `verify:pins` exits non-zero on any manifest or installed-version drift. | reproducibility | `package.json`, three lockfiles, `scripts/verify-pins.mjs`, CI | `scripts/verify-pins.mjs`; `.github/workflows/ci.yml`; `npm run verify:pins` (10/10 OK on 2026-11-30) | implemented |
| `BENCH-002` | Runtime, model, model-file and provider-API pins are exact and immutable: Node full `major.minor.patch`, exact provider model id, positive model-file SHA-256, exact llama.cpp build/commit, exact API version. No alias, major-only range or env-selected unpinned id. | reproducibility | `pins.json` schema, preflight | `pins.json` (`node: "22"`, local model alias) — **currently violated**; `scripts/verify-pins.mjs` skips `node`, `model`, `python` | specified |
| `BENCH-003` | Every result records one run-identity digest over all number-affecting inputs: pins, lockfiles, prompt, fixture, verifier, harness, arm drivers, tool contracts, provider adapter, temperature, max tokens, max turns, trials and the harness git commit. | reproducibility | run-record schema + preflight | current record has only `pinsDigest` and `fixtureDigest` (`src/harness.mjs:114-124`) | specified |
| `BENCH-004` | Prompt and completion token counts are accepted only from the provider's usage report. If any call omits usage, every token aggregate for that trial is `null`; tokens are never estimated from characters, words or heuristics. | integrity | `src/metrics.mjs` `mergeUsage`/`publicUsage` | `test/harness.test.mjs:38-72`; `src/metrics.mjs:6-37` | tested |
| `BENCH-005` | Cached and uncached provider tokens are recorded separately or explicitly declared unrecorded; token totals never silently mix them. | integrity | provider adapter + result schema | adapters keep only `prompt_tokens`/`completion_tokens`; no cache field (`providers/openrouter.mjs:64-71`) | specified |
| `BENCH-006` | Provider latency is provider-reported when the provider supplies it; otherwise each call is measured directly with a monotonic clock around that call and labelled `observed`. Provenance is stored, and latency is never estimated or derived by subtracting other timings from wall clock. | integrity | `src/harness.mjs:23-49,67-72` | direct `performance.now()` measurement exists, but the field is misnamed `providerLatencyMs`; no provenance field or provider-reported field | specified |
| `BENCH-007` | Monetary cost is accepted only from provider-reported billing/usage for that run. If absent, cost is `null`; it is never computed from token counts × a public price table. Any price-derived figure is labelled `estimated` and excluded from measured results. | integrity | result schema + report | no `cost` field in `src/harness.mjs`, `src/report.mjs` or any result JSON | specified |
| `BENCH-008` | Every trial that starts is retained with its error, stop reason, trace and all verdict checks, including failed, aborted, timed-out and max-turn trials. No failure is dropped or retried in place. | integrity | `runArm` catch/finally; `runBenchmark` push | `src/harness.mjs:21-59,96-113`; `test/harness.test.mjs:98-105`; retained 0/3 run named in `RESULTS.md:155-157` | tested |
| `BENCH-009` | The denominator (planned trials × planned arms) is fixed before the first call, recorded in the run, and never changed by optional stopping, retries or post-hoc arm removal; actual started trials must equal the declared denominator. | integrity | preflight + run validation | `trialsDeclared` exists; no check that executed count equals it; `src/harness.mjs:97-124` | specified |
| `BENCH-010` | A published result is immutable and append-only: reruns create a new run id and new artifacts; no edit, overwrite, truncation or silent regeneration is permitted. | integrity | write-once store + manifest | timestamped new files only; `results/` is gitignored; no manifest or overwrite guard (`scripts/bench.mjs:83-89`, `.gitignore:3`) | specified |
| `BENCH-011` | `assertComparable` rejects any pair differing in mode, provider, pins digest or fixture digest, and is invoked before every published comparison table. | safety | `src/report.mjs:60-71`; caller preflight | `test/harness.test.mjs:88-96`; **not called** by `scripts/bench.mjs` or `src/report.mjs:renderMarkdown` | implemented |
| `BENCH-012` | No cross-run or cross-workload comparison is published. Publishable comparisons are between arms inside one result record with identical full identity (pins, prompt, fixture, harness commit, model revision, config, environment, trial count). Two separate runs are never compared as a headline result. | fairness | identity preflight + review | `assertComparable` allows same-key separate runs and omits prompt/harness/model/config/environment; docs state the rule but no test enforces it | specified |
| `BENCH-013` | Every measured run records a sanitised environment sufficient to reproduce it: OS/kernel, CPU model/count, RAM, accelerator and driver, runtime build, provider endpoint class, model revision/file hash, cache state, timezone and run date. No private host, path or credential is recorded. | reproducibility | result schema + preflight | `RESULTS.md:102-119` has a sanitised host profile for Run 2 only; result JSONs have no environment object | specified |
| `BENCH-014` | Every published number resolves to a durable, content-addressed artifact whose recorded identity matches the published table; the reproduction command and required environment variables are documented. | reproducibility | manifest + docs + CI check | Run 1 raw JSON is gitignored; `RESULTS.md:26` cites a local path; no artifact hash is published | specified |
| `BENCH-015` | Each trial gets fresh state, a fresh browser/store and a unique session; arms share no mutable cache, session or in-memory store. Provider-side cache state is controlled or disclosed. Disposal failure cannot erase or mutate a completed trial. | fairness | per-trial factory + isolation test | fresh arm per trial (`src/harness.mjs:100-111`), UUID server sessions (`arms/server.mjs:54-57`); no isolation test; server sessions never deleted | specified |
| `BENCH-016` | Every non-identical arm property is disclosed in `arms/README.md`: mechanism vs guarantee, presentation layer, tool/read strategy, per-arm system prompt and task hints, screen changes after a failed run, and provider/cache differences. Disclosures are versioned with the run. | fairness | disclosure checklist + review | `arms/README.md:22-35`; task-specific hints in `providers/tool-contracts.mjs:5-16` and screen fix disclosed in `RESULTS.md:130-181` | specified |
| `BENCH-017` | One shared verifier defines correctness for every arm; expected values derive from the original fixture plus exactly one authorised correction, never from arm output; no arm-specific override exists. | safety | `src/verdict.mjs`; every `runArm` calls `verifyResult` | `test/harness.test.mjs:19-36`; `src/harness.mjs:82`; `arms/README.md:7-20` | tested |
| `BENCH-018` | Every external figure cites a primary source with an ISO date; secondary and independent sources are labelled; external figures are never presented as this project's measurements, and characters are never converted to tokens. | legal | `pins.json` sources + review | `pins.json:84-114`; `README.md:182-207`; `RESULTS.md:72-76` | implemented |
| `BENCH-019` | The fixture is explicitly synthetic (`fixture: true`), has exactly 20 line items, and contains no real customer, invoice, PHI, PII or secret. | privacy | `loadInvoice` validation + review | `src/workload.mjs:9-22`; `fixtures/invoice.json:1-8`; `test/harness.test.mjs:15-17` | tested |
| `BENCH-020` | No credential, PII, private hostname, internal path or endpoint appears in the repository, results, fixtures, logs or error messages; secrets come only from environment variables and are redacted from any diagnostic. | security | secret scan + redaction + review | `.security-gate.json`; external pinned gate; API key is placed in a Gemini query string (`providers/gemini.mjs:45`) with no redaction test | specified |
| `BENCH-021` | The project is dual-licensed `AGPL-3.0-or-later OR LicenseRef-Commercial`; every source file carries the SPDX header and the licence text states the commercial alternative. | legal | `LICENSE.md`, SPDX headers, package metadata | `LICENSE.md:1-14`; SPDX headers in `src/*.mjs`, `providers/*.mjs`, `scripts/*.mjs` | implemented |
| `BENCH-022` | Third-party licence notices are retained for every distributed dependency, including `@ui-sdk/*` (Apache-2.0), Playwright (Apache-2.0) and React (MIT). | legal | `THIRD-PARTY-NOTICES` + CI check | no consolidated notice file in the repository; only `node_modules` licence files | specified |
| `BENCH-023` | `mode: "selftest"` is never published or compared as a measurement: results are stamped, Markdown carries a warning, and the comparability guard rejects a selftest/measured mix. | safety | fixture provider mode, renderer, comparability | `src/providers.mjs:6-14`; `src/report.mjs:75-78`; `test/harness.test.mjs:74-96` | tested |
| `BENCH-024` | A published performance comparison uses at least 3 trials per arm, reports median `[min,max]`, and makes no confidence-interval or significance claim unless one is computed and its method stated. A single trial is labelled a smoke test. | fairness | report + review | median/range in `src/report.mjs:11-53`; `--trials` default 3 for measured (`scripts/bench.mjs:37`); no minimum enforced | specified |

### Invariant detail — the high-risk identity and measurement rules

```yaml
id: BENCH-003
statement: >
  A result is publishable only if one digest binds every input that can change a
  number: dependency pins and lockfiles, prompt, fixture, verifier, harness,
  arm drivers, tool contracts, provider adapter, temperature, max tokens, max
  turns, trial count, and the harness git commit.
type: reproducibility
enforcement:
  - compute a canonical JSON identity object in the run preflight
  - refuse to write a measured result when any digest is absent
  - store the identity object and its sha256 in every result
evidence:
  - src/harness.mjs (current record: pinsDigest + fixtureDigest only)
  - scripts/bench.mjs (meta has trials + two digests only)
status: specified
failure: RUN_IDENTITY_INCOMPLETE — no result written
```

```yaml
id: BENCH-006
statement: >
  Provider latency is provider-reported when the provider supplies it. When it
  does not, latency for each call is measured directly with a monotonic clock
  around that call and recorded with provenance "observed". No latency is
  estimated, inferred, or obtained by subtracting arm/browser timings from wall
  clock.
type: integrity
enforcement:
  - copy provider-reported latency verbatim when present
  - otherwise performance.now() immediately before and after the provider call
  - result field latencySource = "provider" | "observed"
  - reject records without provenance at publication
evidence:
  - src/harness.mjs:23-49 (direct timing, misnamed providerLatencyMs)
  - src/harness.mjs:67-72 (median of per-turn observed latencies)
status: specified
failure: USAGE_MISSING analogue — latency is null, not estimated
```

```yaml
id: BENCH-007
statement: >
  Cost is accepted only from provider billing/usage for the exact run. If the
  provider does not report it, cost is null. Cost is never reconstructed from
  token counts multiplied by a published price list; any such figure is labelled
  estimated and excluded from measured tables.
type: integrity
enforcement:
  - optional provider cost field copied verbatim
  - result schema distinguishes measured_cost from estimated_cost
  - report prints "not reported" for null cost
evidence:
  - no cost field in src/harness.mjs or src/report.mjs
  - README "What is measured" lists tokens but not cost
status: specified
failure: COST_MISSING — null, aggregate suppressed
```

```yaml
id: BENCH-012
statement: >
  Comparisons are legal only among arms inside one result record whose complete
  run identity is identical. Separate runs and different workloads are never
  compared as a headline result; a same-identity rerun may be reported only as a
  labelled replication check.
type: fairness
enforcement:
  - compare function requires one run id, not a list of reports
  - reject differing prompt/harness/model/revision/config/environment digests
  - documentation lint rejects cross-run tables
evidence:
  - src/report.mjs:60-71 (partial guard)
  - test/harness.test.mjs:88-96
status: specified
failure: NOT_COMPARABLE — both artifacts retained, no table
```

```yaml
id: BENCH-015
statement: >
  Every trial starts from a fresh fixture clone, a fresh arm instance and a
  unique server session; no mutable state, cache or browser context is shared
  between trials or arms. Provider-side caching is disabled or recorded. A
  disposal error is logged and cannot mutate or remove the trial result.
type: fairness
enforcement:
  - per-trial factory and dispose in finally
  - unique session id per trial, server-side session deletion
  - cache flags recorded in run identity
evidence:
  - src/harness.mjs:100-111
  - arms/server.mjs:54-57
status: specified
failure: TRIAL_FAILED with isolation_error; result retained
```

## 6. Bounds and concurrency

| Bound | Value | Notes |
|---|---|---|
| `maxTurns` | 10 default, CLI-configurable | published runs must record the value |
| `trials` | integer ≥ 1; 3 default for measured | published comparison requires ≥ 3 (`BENCH-024`) |
| `max_tokens` | 512 per provider call | fixed across arms; record it |
| temperature | 0 | deterministic request, not a determinism guarantee |
| provider timeout | Gemini 60 s, OpenRouter 120 s, llama.cpp 180 s | timeout is a failed trial |
| concurrency | arms/trials sequential, trial-major order | no parallel or interleaved calls |
| `contextChars` | exact `String.length` of the payload handed to the provider | UTF-16 code units; not bytes and not tokens |
| server sessions | in-memory `Map`, never evicted | unbounded growth; no cross-session sharing |
| result file | unbounded | timestamp to milliseconds; collision overwrite risk |
| clocks | `performance.now()` monotonic per process | not comparable across hosts; wall clock includes setup |

No result claims a confidence interval, significance level or population
estimate. Three deterministic trials describe this workload only.

## 7. Failure and degradation

| Condition | Required behaviour | Current behaviour |
|---|---|---|
| provider omits usage | `usage = {promptTokens:null, completionTokens:null}`; tokens suppressed | implemented (`src/metrics.mjs`) |
| provider HTTP/transport error | failed trial retained with `error`, `stoppedBy: "error"` | implemented (`src/harness.mjs:56-59`) |
| unparseable model JSON | no call; trial continues to max turns and fails the verifier | implemented; retained |
| missing API key/model | refuse to start; no result | implemented in adapters |
| missing/invalid fixture | refuse to start | implemented (`src/workload.mjs:9-22`) |
| pin drift | refuse to start; non-zero exit | implemented (`scripts/verify-pins.mjs`) |
| browser or arm not built | stub arm runs and fails the shared verifier; never skipped silently | implemented (`src/arms.mjs:94-109`) |
| local `BENCH_BASE_URL` absent | must refuse for measured runs | **not implemented** — defaults to `127.0.0.1:8080` (`providers/llamacpp-local.mjs:19-22`) |
| result write failure | abort; never leave a partial file presented as complete | JSON/MD written separately after the run; no atomic rename |
| process crash mid-run | previously completed trials must survive | **not implemented** — the report is written only after all trials |
| secret/PII detected | block publication; rotate if real | external gate only; no local preflight |
| any estimate needed | do not publish a measured number | no estimate path exists |

No silent fallback may substitute the fixture provider, an estimate, a previous
run or a different model.

## 8. Security, privacy, data classes, licensing

**Data classes**

| Class | Example | Handling |
|---|---|---|
| public synthetic workload | `fixtures/invoice.json`, `prompt.txt`, traces | may be published |
| public measurements | turns, tokens, latency, verdicts | may be published with run identity |
| secret | `GEMINI_API_KEY`, `OPENROUTER_API_KEY`, local endpoint | environment only; never persisted or logged |
| private infrastructure | exact host, address, paths, model file location | private record only; sanitised profile in docs |
| model output | provider response text/JSON | synthetic task only; still treated as untrusted input |

- No telemetry or analytics is emitted by the harness.
- No encryption-at-rest is provided; the repository must not contain the
  secrets or private records that would need it.
- Error messages must not echo API keys; the Gemini adapter puts the key in a
  query string, so transport errors need explicit redaction review.
- Results are public artifacts; they must contain no real customer data, PHI,
  PII, credentials, private hosts or internal paths.
- **Licence:** `AGPL-3.0-or-later OR LicenseRef-Commercial`, Project
  lextelligent. Source files carry SPDX headers. Network use of the AGPL path
  triggers the source-offer obligation; the commercial path is separate.
- **Third-party notices:** `@ui-sdk/core`/`react` are Apache-2.0, Playwright is
  Apache-2.0, React is MIT. A consolidated notice file is required and absent.

## 9. Compatibility and migration

- `schemaVersion` is `1`; additive fields are compatible, breaking changes
  require a bump and a migration note.
- A pin/prompt/fixture/verifier/tool-contract change creates a new run
  identity. Historical results are never migrated in place.
- Every historical `pinsDigest` must resolve to a committed pin-manifest
  snapshot. Today `bbb93c88…` resolves to commit `e081786` and `2b018097…` to
  `b830334`; this mapping is not recorded in the results.
- Rollback is by checking out the pinned manifest commit and rerunning; it is
  not by editing a published table.
- Deprecation: an arm or provider adapter may be removed from future runs, but
  its past artifacts and disclosures remain readable.

## 10. Test plan

Required for `hardened` (none are met today):

| Layer | Required test | Current evidence |
|---|---|---|
| unit | token merge is all-or-null; verifier rejects wrong/collateral state; comparability rejects drift | 10/10 hermetic tests pass (`test/harness.test.mjs`) |
| property | random fixtures: exactly one seeded fault; totals/verifier invariants; no token estimate path | absent |
| integration | all four arms, fresh state, failed trial retained, no cross-session state | CI selftest exists; no isolation assertion |
| reproducibility | two runs from the same identity produce the same identity digest; replay from fixtures | absent; Run 1 digest no longer matches HEAD |
| immutability | write-once manifest and hash chain reject edits/overwrites | absent |
| reproducibility | environment capture and model-file hash are present in every measured record | absent |
| security | secret/PII/private-host scan over working tree, history, results and logs | external gate only; no local reproducible scan |
| citations | every source has type/date/url; no external figure appears as a measurement | manual review only |
| adversarial | forged totals, stale version, deleted failure, cross-run mix, null substituted with 0 | partially covered by verifier/comparability tests |

`hardened` requires a **measured** run (not selftest) whose raw artifact,
identity digest and environment are public and whose checks pass in CI. No
`hardened` status is claimed in this document.

## 11. OPEN items

| ID | Question | Owner | Due |
|---|---|---|---|
| `OPEN-BENCH-001` | Publish a pin-manifest snapshot per run (or embed the full manifest) so `bbb93c88…` (Run 1) and `2b018097…` (Run 2) remain resolvable without git archaeology. | owner | 2026-12-07 |
| `OPEN-BENCH-002` | Publish content-addressed raw result artifacts and hashes; stop treating `results/` as local-only if the table is public. | owner | 2026-12-07 |
| `OPEN-BENCH-003` | Implement the complete `BENCH-003` run-identity digest (prompt, harness, arms, tool contracts, lockfiles, config, commit). | owner | 2026-12-14 |
| `OPEN-BENCH-004` | Rename `providerLatencyMs` to an observed-latency field and add provenance; state clearly that latency is harness-observed, not provider-reported. | owner | 2026-12-07 |
| `OPEN-BENCH-005` | Capture provider-reported cost when available; otherwise publish `null` and stop quoting cost comparisons. | owner | 2026-12-14 |
| `OPEN-BENCH-006` | Make Node, Python and model pins exact; make `verify-pins` fail (not skip) for these kinds; verify lockfile integrity. | owner | 2026-12-14 |
| `OPEN-BENCH-007` | Publish the local model file SHA-256 and exact llama.cpp build; decide whether exact hardware reproduction is claimed or only method reproduction. | owner | 2026-12-14 |
| `OPEN-BENCH-008` | Make `assertComparable` mandatory, add prompt/harness/model/config/environment dimensions, and forbid cross-run tables in docs lint. | owner | 2026-12-14 |
| `OPEN-BENCH-009` | Add write-once result storage, a manifest/hash chain, atomic writes and collision-safe run ids. | owner | 2026-12-21 |
| `OPEN-BENCH-010` | Add an arm-isolation test: unique session, no shared state, cache flags, disposal failure retained. | owner | 2026-12-21 |
| `OPEN-BENCH-011` | Review per-arm system prompts/tool contracts for task hints; disclose or equalise them and version the text with the run. | owner | 2026-12-14 |
| `OPEN-BENCH-012` | Add `THIRD-PARTY-NOTICES` covering distributed dependencies. | owner | 2026-12-21 |
| `OPEN-BENCH-013` | Add a local reproducible secret/PII/private-host scan and redaction test for provider errors. | owner | 2026-12-21 |
| `OPEN-BENCH-014` | Publish the retained 0/3 failed run (or its hash) so the failed-trial claim is independently auditable. | owner | 2026-12-07 |
| `OPEN-BENCH-015` | Link the CI run/artifact that supports the release checklist; avoid “hardened” language until then. | owner | 2026-12-07 |

## 12. Change log

| Date | Change | Version |
|---|---|---|
| 2026-11-30 | Initial invariant spec: pins, measured-only metrics, failed-trial retention, comparison rules, reproducibility, append-only results, arm isolation, citations, synthetic data, licensing. | 0.1.0 |
