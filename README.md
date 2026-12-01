# flake-stability-auditor

![logo](logo.png)

This repository is a **showcase**: it shows real output from real runs. The full skill (script + instructions) is available on Agensi.

## Sample output (real run, excerpt)

From `flaky-fixture-report.md`:

```markdown
# Flake stability audit

Command: `node --test --test-reporter=tap examples/flaky-fixture/flaky.test.mjs` — **25 runs**, 7 tests observed (parse mode: tap).

**Verdict:** suite fully green in **0/25 runs**. Grades: 3 Stable, 0 Watch, 4 Flaky, 0 Broken.

| Test | Fails | Fail rate | Wilson 95% CI | Grade |
|---|---|---|---|---|
| async wait finishes inside its time budget | 18/25 | 72.0% | 52.4%–85.7% | Flaky |
| order-dependent pair (planted) > pair A increments the shared counter and sees 1 | 17/25 | 68.0% | 48.4%–82.8% | Flaky |
| random draw lands in the winning band | 12/25 | 48.0% | 30.0%–66.5% | Flaky |
| order-dependent pair (planted) > pair B expects the shared counter to start at 0 | 8/25 | 32.0% | 17.2%–51.6% | Flaky |
| stable: arithmetic identity holds | 0/25 | 0.0% | 0.0%–13.3% | Stable |
| stable: array sort order is fixed | 0/25 | 0.0% | 0.0%–13.3% | Stable |
| stable: string normalization is deterministic | 0/25 | 0.0% | 0.0%–13.3% | Stable |

## Quarantine-ready list

### async wait finishes inside its time budget — Flaky

- Fail rate **72.0%** (18/25), Wilson 95% CI 52.4%–85.7%
- Declared at examples/flaky-fixture/flaky.test.mjs:32
- Likely cause: **timing**
  - examples/flaky-fixture/flaky.test.mjs:34 — timer / sleep: `await sleep(10);`
- Suggested fix: Replace fixed sleeps with condition polling or fake timers; assert on state, not elapsed wall time.

### order-dependent pair (planted) > pair A increments the shared counter and sees 1 — Flaky

- Fail rate **68.0%** (17/25), Wilson 95% CI 48.4%–82.8%
- Declared at examples/flaky-fixture/flaky.test.mjs:40
- Likely cause: **shared-state**
  - examples/flaky-fixture/flaky.test.mjs:12 — mutable module state 'shared' (2 mutation sites): `const shared = { count: 0 };`
- Suggested fix: Reset shared state in beforeEach or give each test a fresh fixture; make tests order-independent.

### random draw lands in the winning band — Flaky

- Fail rate **48.0%** (12/25), Wilson 95% CI 30.0%–66.5%
- Declared at examples/flaky-fixture/flaky.test.mjs:27
- Likely cause: **randomness**
  - examples/flaky-fixture/flaky.test.mjs:28 — unseeded randomness: `const draw = Math.random();`
- Suggested fix: Seed the RNG or inject a deterministic stub; assert on invariants/distribution, not a single draw.

### order-dependent pair (planted) > pair B expects the shared counter to start at 0 — Flaky

- Fail rate **32.0%** (8/25), Wilson 95% CI 17.2%–51.6%
- Declared at examples/flaky-fixture/flaky.test.mjs:47
- Likely cause: **shared-state**
  - examples/flaky-fixture/flaky.test.mjs:12 — mutable module state 'shared' (2 mutation sites): `const shared = { count: 0 };`
- Suggested fix: Reset shared state in beforeEach or give each test a fresh fixture; make tests order-independent.

## Static nondeterminism scan

Scanned 1 test file(s); 7 nondeterminism signal(s) found.

| Class | Location | Signal |
|---|---|---|
| timing | examples/flaky-fixture/flaky.test.mjs:11 | timer / sleep |
| randomness | examples/flaky-fixture/flaky.test.mjs:28 | unseeded randomness |
| wall-clock | examples/flaky-fixture/flaky.test.mjs:33 | wall-clock read |
| timing | examples/flaky-fixture/flaky.test.mjs:34 | timer / sleep |
| wall-clock | examples/flaky-fixture/flaky.test.mjs:35 | wall-clock read |
| timing | examples/flaky-fixture/flaky.test.mjs:42 | timer / sleep |
| shared-state | examples/flaky-fixture/flaky.test.mjs:12 | mutable module state 'shared' (2 mutation sites) |

## Method & honest limits

Fail rate = failed runs / observed runs per test; the Wilson interval is the 95% confidence range for the true fail probability — with few runs it is wide, so treat low-run grades as provisional and raise `--runs` before quarantining on a borderline call. Grades: Stable = never failed; Watch = failed rarely (<10%); Flaky = both outcomes at ≥10%; Broken = (almost) always failing. Cause classification correlates each flaky test's body and its file's module-level state with static nondeterminism patterns — it is evidence-ranked suspicion, not proof; a flake whose cause lives in a dependency or fixture outside the scanned test files will read "unclassified". Per-test parsing needs TAP (node:test `--test-reporter=tap`) or PASS/FAIL lines; otherwise the audit falls back to whole-suite exit codes.
```

## Get the full skill

**→ [Mas Boy's creator profile on Agensi](https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria)** — $9.99; the direct listing link replaces this line the moment it goes live.

## Pair it with

Flake Stability Auditor tells you which tests to quarantine and why. Pair it with Test Generator Pro to grow coverage on the code those flaky tests were guarding, and Project Doctor to make sure the machine running the suite isn't the real source of the flake (runtime, deps, .env parity, ports). See the creator profile.

---

Disclosure: links to Agensi on this page are affiliate links — if you sign up through them, Mas Boy may earn a commission at no extra cost to you.
