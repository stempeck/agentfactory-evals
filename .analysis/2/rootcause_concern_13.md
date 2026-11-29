# Concern #13 Investigation: the grader (C1 held-back tests, C2 "the agent's tests pin its change" by hunk removal, C3 scope) is mechanical and valid, and the D instrument checks can be run

**Investigated by**: Sub-agent
**Date**: 2026-11-29

## Verdict: VALIDATED

## Summary

C1 and C3 are mechanical and can be built. C2, the second check B consequence 1 adds to catch "tests that enforce nothing", is not valid as written.

Throwaway experiments in Go, Python and Node show that removing one hunk at a time and counting "at least one agent test fails" goes wrong in several ways:
- It counts compile, vet, import and load errors as "pinned".
- It counts a test the agent left red as pinning every hunk (100%).
- It gives tests that assert nothing 62%, against 69% for real tests on the same change.
- Its denominator changes with the diff context setting (69% at `-U3`, 50% at `-U10`).
- It scores doc, comment, rename and move hunks.
- Selecting a build-tagged test by name without its tag gives `[no tests to run]` with exit 0, which reads as "unpinned".

The text says C2 is "the check `fable-review` performs by hand ... made mechanical". That is not accurate. The shipped `fable-review` formula requires a green control first and treats build errors as not evidence. It requires compiling mutations, excludes flaky tests, and runs per-conjunct mutations against the whole package. It also says outright that hunk-level batches "miss the small ones".

C2 also has no per-item pass/fail, yet F.2 and D grade a "pass count on C2". And the SWE-bench harness that C names cannot run the agent's own tests at all.

For D:
- The noise-floor check can be run, but only once C2 has a binary.
- No shipped profile is "smallest model, lowest thinking level", so the planted-regression profile has to be authored.
- The history check uses private commits and runs only on the operator's machine, as G says.
- The P07/C3 half of the history check has no pass criterion (C3 has "no threshold", and P07 was closed rather than merged), yet F.1 makes it a stop condition.

Per-mutation cost is small for Go (about 4.5 s on agentfactory's largest package). It still has to run inside each item's own environment.

## Scope and method

- Read the whole of `IMPLREADME.md`, which is the authority and was left unmodified. Read the mutation step of `fable-review` and the pinning-test step of `fable-implement`. The installed copies are byte-identical to the public ones at `internal/cmd/install_formulas/*.formula.toml` in the open-source agentfactory at `54e6f11` (checked with `diff -q`), so public line numbers are cited.
- Built throwaway experiments under the session scratchpad (`<scratch>/c13/`, not committed):
  - a Go module and a Python package, each with a base commit and an "agent" commit containing one hunk of every shape in question;
  - a Node pair (ESM and CJS);
  - a literal C2 harness (`c2.py`) that reverse-applies one hunk at a time and runs only the tests the agent added or edited;
  - a per-mutation cost measurement on the one public `fable-implement` pull request in agentfactory's history (`ef5287e`, #139).
- `/tmp` (and so the scratchpad) is mounted `noexec`, so compiled Go test binaries cannot run there. Go's per-run temp dir was pointed at the existing, empty `~/.cache/af-test`, which is the same workaround `fable-review` prescribes (`fable-review.formula.toml:797`: "`TMPDIR`/`GOTMPDIR` under `~/.cache/af-test`"). Go deletes its `go-build*` dirs on exit, and the directory was confirmed empty afterwards.
- `pro-data/` was not read. The history check is assessed only from what IMPLREADME itself states.

## 5-Whys Analysis

### Why #1: Why might "the agent's tests pin its change" (C2) fail to measure what B says it must?

B consequence 1 (IMPLREADME:299-301) needs a check that sees "a change can pass every held-back test while its own tests enforce nothing". C2 (IMPLREADME:309-312) defines it as: remove each non-test hunk, run the agent's added or edited tests, and count the hunk pinned if "at least one must fail". "Fail" here is a process outcome (non-zero exit). It is not a test assertion.

Every failure mode below makes a test run fail without any assertion having pinned the removed behaviour. Measured on the Go module, 13 non-test hunks, `-U3` (`go_run_U3.txt`):

| Hunk (shape) | Literal C2 | Why it failed | Correct verdict |
|---|---|---|---|
| `calc.go#1` call site of new `Clamp` (tested) | pinned | `--- FAIL: TestProcessClamps` | pinned |
| `clamp.go#1` new file defining `Clamp` (tested) | pinned | BUILD-FAIL `undefined: Clamp` | pinned only via a compiling stub |
| `label.go#1` / `#2` import `strings` and its use (tested) | pinned / pinned | BUILD-FAIL (undefined / "imported and not used") | pinned as a group (group run gives TEST-FAIL `TestLabelTrims`) |
| `home.go#1` / `#2` import `os` and its use (**untested**) | pinned / pinned | BUILD-FAIL | **unpinned** (group run PASS) |
| `report.go#2` new `Scale` (**untested**) | pinned | BUILD-FAIL `undefined: Scale` | **unpinned** (compiling stub PASS) |
| `report.go#1` only call site of `Scale` | unpinned | PASS | unpinned |
| `calc.go#2` + `util.go#1` move of `Helper` (pure refactor) | pinned / pinned | BUILD-FAIL (redeclared / undefined) | not scoreable (group run PASS, equivalent mutant) |
| `double.go#1` comment only | unpinned | PASS | not code: should not count |
| `double.go#2` local rename (pure refactor) | unpinned | PASS | equivalent: should not count |
| `README.md#1` docs | unpinned | PASS | not code: should not count |

- **Literal C2: 9/13 = 69%.**
- **Corrected** (score only code hunks; group or stub non-compiling ones; drop docs, comments and refactors): **4/8 = 50%**.
- Literal C2 overstates by counting compile errors as pins.

### Why #2: Why can't the harness just tell a compile/import error from a test failure?

Because the exit code is the same in most toolchains. Only structured output separates them, and that differs per language and per runner flag:

| Toolchain | Assertion failure | Build/collect/load failure | Other |
|---|---|---|---|
| `go test` (go1.27.4) | exit 1, `--- FAIL:` | **exit 1**, `FAIL <pkg> [build failed]`; `-json` emits `Action: "build-fail"` | a vet failure inside `go test` (`fmt.Sprintf format %s reads arg #2`) is also exit 1 `[build failed]`; a `-run` that matches a build-tagged test without `-tags` gives `ok ... [no tests to run]` **exit 0** |
| pytest 9.0.3 | exit 1 | exit **2** when selecting by file or `-k`, but exit **4** when selecting by node id (`path::test`) | missing symbol accessed at call time (`core.clamp`) gives **exit 1** with `AttributeError`/`NameError`, the same as an assertion |
| `python -m unittest` | exit 1 (`failures=1`) | **exit 1** (`errors=1`, `_FailedTest`) | any runtime exception in a test is also an "error", so errors alone do not mean "not pinned" |
| `node --test` (v22.23.5) | exit 1, `# fail 1` | **exit 1**, `# tests 1 # fail 1` (ESM `SyntaxError ... does not provide an export named`) | CJS gives a `TypeError` at call time, reported as a test failure |

So separating the cases needs a per-language classifier: `go test -json` build-fail events, pytest exit codes plus the exception type, the unittest error/failure split, and Node TAP plus the error class. Even then, a dynamic language cannot reliably separate "symbol removed" from "behaviour wrong" (pytest style 2: `AttributeError` inside a test body).

The Python run also shows the effect depends on the language. In Go, "add an import plus an untested use of it" is spuriously pinned (unused import is a compile error). In Python the same shape is correctly unpinned (`core.py#1` PASS).

### Why #3: Why does literal C2 fail to detect the very category it exists for?

Because compile-error pins do not depend on assertions.

- **Vacuous tests.** Replacing the agent's three tests with tests that call the functions and assert nothing (`_ = Clamp(150, 0, 100)`) gives **literal C2 = 8/13 = 62%**, against 69% with real tests. A compiling stub mutation (`Clamp` body changed to `return x`) separates them cleanly: real tests give `--- FAIL: TestClamp`, `--- FAIL: TestProcessClamps`, while vacuous tests give `ok`. Corrected C2 is 0% for the vacuous tests.
- **Red control.** Adding one test that fails at HEAD (`TestLeftRed`) gives **13/13 = 100%**, including the docs and comment hunks.
- **Diff parameter.** The same change is 14 hunks at `-U0` and `-U3`, but 9 at `-U10`. Literal C2 is 69% at `-U0`/`-U3` and **50% at `-U10`**. At `-U10` the genuinely pinned call-site hunk merges with the `Helper` deletion and becomes a BUILD-FAIL. In Python at `-U3`, the untested `title()` change merged with the tested `clamp` definition into one hunk (`core.py#3`).
- **Rename detection.** A pure rename is 2 hunks with `--no-renames` and 0 hunks with `-M`. C2 fixes none of these parameters.

### Why #4: Why does C2 not inherit `fable-review`'s safeguards, as the text implies?

C (IMPLREADME:311-312) calls C2 "the check `fable-review` performs by hand when it mutates code under a test, made mechanical". But the shipped procedure (`internal/cmd/install_formulas/fable-review.formula.toml`) differs from C2 on every point that matters above:

- **Selected, not exhaustive.** It verifies "the load-bearing ones" by mutating "the key production change with a TARGETED edit" (:785, :788), not every hunk.
- **Green control first.** It runs "the FULL package there once as the control (it must be GREEN before any mutation is judged — a red control voids every verdict ...)" (:797).
- **Build errors are not evidence.** "A mutation whose only test failure is a BUILD error (an unused variable, a bad edit) is not evidence: redo it with a compiling mutation before drawing a conclusion" (:797).
- **Flaky exclusion and attribution.** "Under parallel runs a few environment-sensitive tests flicker ... exclude them from every verdict — a mutation is KILLED only by a test named for the path it broke" (:797).
- **Granularity.** "hunk-level batches prove the big changes are pinned and miss the small ones", so it also deletes each new boolean operand, early return and guard "ONE AT A TIME ... and run the whole package (`go test ./<pkg>/`, never a `-run` pattern — the test that would catch it is not always the one you would name)" (:805-809). Its worked example: "nine hunk-level mutations went red and the one per-conjunct run was the only one that stayed green" (:811-812).
- **Weakened expectations.** Every changed or deleted expectation is classified as encoding the old bug or as weakened (:801-803). C2 runs edited tests but never asks whether they were loosened.
- **No-tests record.** "If the PR adds no tests: the log opens `Reverted: NONE — NO-TESTS`" (:821). C2 does not define the measure when there are no agent tests or no non-test hunks (0/0).

`fable-implement`'s own pinning rule rejects the same artifacts. "A test that fails for an **unpredicted** reason (typo, import error, wrong fixture) is not pinning anything" (`fable-implement.formula.toml:710-711`). It also adds "protective" DO-NOT-CHANGE assertions that "SHOULD pass now and keep passing" (:695-696, :703). These are agent-added tests that by design pin no hunk, so they must not be counted against the agent.

So C2 as written is neither the `fable-review` check nor compatible with `fable-implement`'s own definition of pinning.

### Why #5: Why can't C2 (and parts of D and F) be run as specified even once fixed?

1. **The named harness cannot compute it.** C says public items are graded with "the SWE-bench evaluation harness as it stands" (IMPLREADME:319-324). Checked against public source:
   - The eval script resets the files touched by the gold test patch to base, applies the gold `test_patch`, and runs only those files. In v4.0.4 `swebench/harness/test_spec/python.py`, `reset_tests_command = f"git checkout {base_commit} {' '.join(test_files)}"`, then `git apply -v -` of the test patch, and `test_cmd` joined with `get_test_directives(instance)` derived from the test patch's `diff --git` lines.
   - On main, `make_test_spec` reads a prebuilt `instance["eval_script"]` instead (`swebench/harness/utils.py`), and `run_evaluation.py` offers no flag for a custom test command. Predictions are keyed by `instance_id` (`predictions = {pred["instance_id"]: pred ...}`), so one run grades one prediction per instance.
   - The agent's own tests are therefore never run. Where they share a file with the gold tests they are overwritten. C2 needs its own runner inside the instance's environment.
   - The harness interface also differs between v4.0.4 and main, so "as it stands" must be pinned to a version (IMPLREADME:323-324 already says "recalled, not checked").
2. **No per-item binary.** C2 is "the share of hunks pinned" (IMPLREADME:311), yet:
   - F.2 requires "the candidate's pass count on C1 and on C2" (IMPLREADME:385-386);
   - D's noise floor counts "how often two identical runs disagree on pass or fail" (IMPLREADME:330);
   - D's planted regression must "score worse ... on C1 or C2" (IMPLREADME:331).
   None of these is defined until C2 has a per-item pass rule and an aggregate fixed before the runs (F: "Fixed before the runs", IMPLREADME:381).
3. **"Tests the agent added or edited" is not mechanical across repositories.** git's hunk header for the hunk that adds `TestClamp`, `TestProcessClamps` and `TestLabelTrims` reads `@@ -13,3 +13,21 @@ func TestHelper(t *testing.T) {`, an existing test the agent never touched. A naive span mapper also mis-attributed `TestHelper` (Go) and `test_add` (Python) because of lines appended after their bodies. It needed an end-of-body rule (AST in practice).

   The one public `fable-implement` PR (`ef5287e`, #139) shows the real-world cases:
   - a **comment-only** edit inside `TestSessionStartOutputFitsInlineLimit_EveryRole`, in a `//go:build integration` file whose own comment says the sweep takes about 15 s;
   - a **comment-only** edit on the helper `installNoopLaunchSession`;
   - new tests plus new non-test helpers (`mtiRecipe`, `mtiGoTestRuns`) inside `makefile_test.go`.

   Selecting the tagged test by name without `-tags=integration` gives `ok ... [no tests to run]`, exit 0. Path conventions also differ:
   - Go `_test.go` plus `testdata/`;
   - pytest `python_files` (configurable) plus `conftest.py`;
   - Django `tests/` modules run by `tests/runtests.py` with module labels (SWE-bench's Django special case strips `tests/` and `.py` and converts `/` to `.`);
   - Node `*.test.*`.
4. **Where and at what cost.** C2 has to run where the repository's dependencies are: the instance image, or the factory container G requires to run the suite (IMPLREADME:406-408). It runs as one container per item, looping over units serially.

   Measured on a `git archive` of `ef5287e`, package `internal/cmd` (546 `.go` files, 442 of them tests), only the agent's tests selected, 18-core arm64:

   | Run | Time |
   |---|---|
   | Cold build | 6.6 s |
   | Warm control | 0.44 s |
   | Makefile or docs mutation (no rebuild) | 0.41–0.43 s |
   | One-line Go-source mutation (rebuild and relink) | **4.4–4.6 s each** (3 runs) |

   Agentfactory's public history, last 63 first-parent commits, the 40 that touch `*_test.go`: code hunks (excluding docs, tests and testdata) median 19.5, p75 98, max 602.

   | Diff size | Per-trial C2 cost (Go) |
   |---|---|
   | Median | about 1.5 min |
   | p75 | about 7.4 min |
   | Max | about 45 min |

   This is before grouping retries for non-compiling hunks, and before `fable-review`-style whole-package runs, which multiply the cost by the package's test time. Small next to the 62-minute median trial, but unbounded for large diffs, so it needs a cap.

   On that PR, literal C2 scores 1/2. Reverting the Makefile hunk is a genuine kill (`--- FAIL: TestMakeTestIntegrationPerPackageBudget/the_root-module_run_allows_each_package_6m0s`). The docs hunk (`idioms.md`) passes, so it counts against the agent.

**Root cause:** C2 states a mutation-testing idea at the level of textual diff hunks and process exit codes. It does not state the rules that make it valid, all of which `fable-review` already encodes:
- what counts as code;
- what counts as a kill;
- what to do with non-compiling mutants;
- a green control;
- fixed diff parameters;
- a per-item pass rule.

The design inherited the claim "made mechanical" without the procedure. The surrounding text (F.2, D, 3.6, 5.1) assumes C2 yields a pass/fail it does not define.

## Other sub-claims in the concern

**C1 (held-back tests).** The scheme holds and the harness supports it.
- `swebench/harness/grading.py` (main) computes FULL when f2p == 1 and p2p == 1, PARTIAL when 0 < f2p < 1 and p2p == 1, otherwise NO. It returns `tests_status` with `FAIL_TO_PASS`/`PASS_TO_PASS` success and failure lists, which is what E2's partial credit (IMPLREADME:368-369) needs.
- Two gaps:
  - When the log carries `APPLY_PATCH_FAIL`, `TESTS_ERROR` or `TESTS_TIMEOUT`, grading does `return {}, False`. There is no per-test status, so partial credit must be defined for that case (0, with the cause recorded).
  - **Held-back tests that name an identifier the reference fix introduced** fail a correct solution that chose another name. In Go this also fails every other test in the package. The agent named its helper `ClampInt`, the held-back test calls `Clamp`, and the result is `undefined: Clamp ... [build failed]`. Neither the pass-to-pass tests nor the behaviour-only fail-to-pass test ran; with the reference's name, all four pass.
- SWE-bench Verified's human annotation filtered such over-specific tests (recalled, not checked). For items from agentfactory's history and other repositories, 3.3's admission check ("reference passes, starting state fails", IMPLREADME:126-128) does not detect this.

**C3 (scope).** Mechanical and runnable (`git diff --numstat`). But "beside the reference fix's" (IMPLREADME:313) compares different partitions. SWE-bench separates `patch` (code) from `test_patch`, while an agent diff mixes code, tests and docs; the toy agent diff splits as code 38, test 18, docs 1 added lines. C3 must report the same partitions for both sides.

**3.6 and 5.1.** The 3.6 table gives implementing agents "held-back tests" only (IMPLREADME:143). 5.1 asks for "pass or fail per test group" (IMPLREADME:171). C2, a share, is graded in F.2 and is a column of the outcome table (IMPLREADME:22). The three must be reconciled.

**B consequence 1** holds as a premise. In the experiment, the held-back tests do not depend on the agent's tests, so vacuous agent tests leave C1 unchanged. But literal C2 barely separates them (62% against 69%), so the second check does not yet supply what consequence 1 asks for.

**D instrument checks.**

| Check | Runnable as specified? | What blocks or weakens it |
|---|---|---|
| Noise floor (IMPLREADME:330) | Yes, for C1 and busy time | "disagree on pass or fail" is undefined for C2 until C2 has a per-item binary |
| Planted regression (IMPLREADME:331) | Not with shipped config | The pinned open-source `.agentfactory/models.json` has profiles `opus-5-5`, `opus-5-5-high`, `sonnet-5-5`, `fable-5`, `fable-5-2`, `opus-4-8`, `opus-5` (all `xhigh` except `opus-5-5-high`) plus non-Claude `codex`/`lmstudio`. Haiku appears only as the haiku-class alias in `default`, and no profile is `low`. The "smallest model, lowest thinking level" profile must be authored, and its window checked (threat 8, IMPLREADME:519-521). "Worse" has no margin; F.2's "lower of the two baseline runs" is the natural rule but D and F.1 do not state it. Literal C2's insensitivity to vacuous tests (above) weakens the "or C2" branch. |
| History check (IMPLREADME:332) | Only on the operator's machine | The cases are private commits (G, IMPLREADME:403-405), so it cannot run in CI or a fresh clone (not examined further here, by design). At design level: the P20/C2 half inherits every literal-C2 artifact above, in a Go codebase where unused-import and undefined-symbol build failures are the rule. The P07/C3 half has no mechanical criterion: C3 has "No threshold" (IMPLREADME:314), and P07 was closed, not merged (IMPLREADME:272-275), so "the reference fix's" size must first be named. F.1 makes "the history check agrees" a stop condition (IMPLREADME:383-384) on a check with no pass rule. |

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| C2 definition | IMPLREADME.md:309-312 | "for each hunk at least one must fail. The measure is the share of hunks pinned ... made mechanical" |
| C2 is required because held-back tests miss vacuous tests | IMPLREADME.md:299-301 | "A change can pass every held-back test while its own tests enforce nothing" |
| F.2 and D grade C2 as pass/fail | IMPLREADME.md:330-331, 385-386 | "disagree on pass or fail"; "scores worse ... on C1 or C2"; "pass count on C1 and on C2" |
| C3 has no threshold; P07 closed | IMPLREADME.md:313-314, 274-275 | "No threshold is set"; "rejected as scope creep ... (P07, 1,189 added lines)" |
| Harness interface unverified in the text | IMPLREADME.md:319-324 | "The harness's interface is recalled, not checked" |
| fable-review: green control, build error is not evidence, flaky exclusion | agentfactory `internal/cmd/install_formulas/fable-review.formula.toml:797` | "a red control voids every verdict"; "A mutation whose only test failure is a BUILD error ... is not evidence" |
| fable-review: hunk level misses small changes; whole package, never `-run` | same file:805-812 | "hunk-level batches prove the big changes are pinned and miss the small ones" |
| fable-review: targeted, load-bearing only | same file:785, 788 | "Verify the load-bearing ones"; "the key production change with a TARGETED edit" |
| fable-implement: import error is not pinning; protective tests pass by design | `fable-implement.formula.toml:695-696, 703, 710-711` | "(typo, import error, wrong fixture) is not pinning anything" |
| Installed formulas equal the public ones | `diff -q` installed against `install_formulas/` | `SAME` for both |
| No mutation or hunk tool in agentfactory | grep of `*.go` for `hunk`/`mutat` | only a comment and test names; no tooling |
| SWE-bench resets the gold test files and runs only them | SWE-bench v4.0.4 `swebench/harness/test_spec/python.py` (https://github.com/SWE-bench/SWE-bench) | `reset_tests_command = f"git checkout {base_commit} {' '.join(test_files)}"`; `get_test_directives` from `diff --git a/.* b/(.*)` |
| SWE-bench main: prebuilt eval_script, no custom test flag, one prediction per instance | SWE-bench main `harness/utils.py`, `harness/run_evaluation.py` | `parse_eval_script(instance["eval_script"])`; `predictions = {pred["instance_id"]: pred ...}`; `--timeout` default `1_800` |
| SWE-bench grading supports partial credit; no status on errors | SWE-bench main `harness/grading.py` | `elif f2p < 1 and f2p > 0 and p2p == 1: PARTIAL`; bad codes give `return {}, False` |
| Shipped profiles lack a weakest profile | agentfactory `.agentfactory/models.json` @54e6f11 | no `low`, no Haiku main-model profile |
| Public fable-implement PR's test edits | agentfactory `ef5287e` diff | comment-only edits in `integration_test.go` (`//go:build integration`) and on helper `installNoopLaunchSession` |

## Tests Performed

`<scratch>` is the session scratchpad. Nothing there is committed.

| Test | Command | Result |
|---|---|---|
| Literal C2, Go, `-U3` | `python3 -I c2.py go HEAD~1 HEAD go` | 9/13 = 69% pinned; 8 of the 9 are BUILD-FAIL; 1 genuine TEST-FAIL |
| Corrected C2, Go (groups plus compiling stubs) | `--group home.go#1+home.go#2` etc.; `sed` stub of `Clamp`/`Scale` | label group TEST-FAIL; home, report and move groups PASS; Clamp stub FAIL (real tests); Scale stub PASS, so 4/8 = 50% |
| Diff-parameter sensitivity | same with `--unified 0/3/10` | 14/14/9 hunks; 69%/69%/50% |
| Vacuous agent tests | `c2.py go-vac ...` | **62%** literal; stub mutation shows `ok` (0% corrected) |
| Agent test red at HEAD | `c2.py go-red ...` | CONTROL exit 1; **13/13 = 100%** literal |
| Go exit codes | `go test`, `go test -json`, three failure kinds | exit 1 for build, vet and assertion alike; only `-json` `build-fail` or `[build failed]` separates them |
| Build-tagged test selected without tag | `go test -run '^TestSessionStartOutputFitsInlineLimit_EveryRole$' ./internal/cmd/` | `ok ... [no tests to run]`, exit 0 |
| Python, from-import style | `c2.py py ... python` | 3/4 = 75%; collection errors give **exit 4** (node-id selection); untested import-plus-use correctly PASS |
| Python, attribute-access style | `c2.py py main~1 style2 python` | removed symbol gives exit 1 `AttributeError/NameError`, indistinguishable from an assertion by exit code |
| pytest selection modes | broken import, by file / `-k` / node id | exit 2 / 2 / **4** |
| unittest | import error vs assertion | both exit 1; `errors=1` vs `failures=1` |
| Node | ESM missing export, CJS missing export, assertion | all exit 1, `# fail 1`; `SyntaxError` / `TypeError` / assertion |
| Hunk header names wrong test | `git diff HEAD~1 HEAD -- calc_test.go` | `@@ ... @@ func TestHelper(t *testing.T) {` for added `TestClamp` and the others |
| Rename detection | `git diff --no-renames` vs `-M` | 2 hunks vs 0 |
| C1 name coupling (Go) | held-back test calls `Clamp`; agent named it `ClampInt` | `undefined: Clamp ... [build failed]`; pass-to-pass tests not run; with the same name, 4/4 PASS |
| Real-world C2 on public `fable-implement` PR | revert Makefile hunk / docs hunk, run the agent's new tests in `internal/cmd` | Makefile gives `--- FAIL: TestMakeTestIntegrationPerPackageBudget/..._6m0s`; docs PASS; literal 1/2 |
| Per-mutation cost (agentfactory `internal/cmd`) | `time go test -run <agent tests> ./internal/cmd/` | cold 6.6 s; warm 0.44 s; Go-source mutation 4.4–4.6 s |
| Hunk distribution, public history | `git diff -U3 c~1 c` over the last 63 first-parent commits | commits touching tests (n=40): code hunks median 19.5, p75 98, max 602 |

## Conclusion

**VALIDATED.** The risk is real: the grader is only partly valid, and several D/F checks cannot be run as specified.

What holds:
- C1's fail-to-pass/pass-to-pass scheme is mechanical, and SWE-bench's grading supports it, including E2's partial credit.
- C3 is mechanical.
- B consequence 1's premise holds.
- The noise floor can be run.
- The history check is correctly confined to the operator's machine.

What does not hold:
- C2 as written is not a valid measure (Why #1–#3).
- C2 is not `fable-review`'s check made mechanical (Why #4).
- C2 has no per-item binary, yet F.2 and D grade one (Why #5.2).
- The named harness cannot compute C2 (Why #5.1).
- No shipped profile is the planted regression's "weakest available profile".
- The P07/C3 history check has no pass criterion, but gates F.1.
- C1 admits name-coupled held-back tests for items that do not come from SWE-bench Verified.

**What the design must do:**

1. **Specify C2 as a procedure.**
   - Fix and record the diff parameters (for example `git diff -M -U0 --diff-algorithm=histogram`).
   - Classify every changed file per repository as test (including `testdata/`, fixtures, `conftest.py`), code, or non-code (docs, generated files, lockfiles). Detect comment-only and whitespace-only hunks by token or AST diff. Score only code hunks, and report the rest.
2. **Select the agent's tests from an AST map.** Map changed executable lines to test functions, ignoring comment-only test edits. An edited test helper expands the selection to its file or package. Carry build tags and markers (Go `//go:build`, pytest markers). Treat "no tests ran" (`[no tests to run]`, pytest exit 5) as a harness error, never as "unpinned".
3. **Require a green control.** Run the selected tests on HEAD at least twice. Exclude any test not green in every control run. If none remain, record C2 = 0 with reason `NO-GREEN-TESTS`; if the agent added no tests, record `NO-TESTS`. Define the 0/0 case.
4. **Define a kill per language from structured output.** Use `go test -json`, pytest junit-xml plus exit code, the unittest result object, and Node TAP. Classify each run as KILLED (an assertion or test failure in a selected test), NOT-KILLED, NON-COMPILING (build-fail, setup-fail, vet, collection or load error), or HARNESS-ERROR.
5. **Never count a NON-COMPILING unit as pinned.** Either grow it into the smallest compiling group of hunks (a definition plus its call sites, an import plus its uses, both halves of a move) and score the group, or apply a compiling, language-aware mutation (stub the body or return the zero value), as `fable-review` does. Otherwise report it as UNSCOREABLE.
6. **State the measure and the item pass rule.** Measure = KILLED / scoreable units, with unscoreable and excluded counts beside it. Fix a per-item C2 pass rule (for example measure = 1.0) and an aggregate before the runs, so that F.2's "pass count on C2", D's noise-floor disagreement and D's "worse on C2" are defined. Either drop the claim that C2 is `fable-review`'s check or adopt that check's rules. Reconcile 3.6, 5.1 and the outcome table so that C2 is part of the implementing agents' grader.
7. **Build C2's own runner**, not the SWE-bench harness, which only ever runs the gold test files. Run it inside each item's environment (the instance image, or the factory container G requires), one container per item, units serial, a per-item time cap, and the C2 cost recorded. Pin the SWE-bench version used for C1: v4.0.4 and main differ.
8. **Commit synthetic grader fixtures as instrument tests of C2 itself.** Ones like these experiments are allowed under the seed-data rule 4, IMPLREADME:461-462. They should assert:
   - vacuous tests score 0;
   - a red control voids the score;
   - an untested import plus use is not pinned;
   - a pure move is not scored;
   - docs and comment hunks are excluded;
   - the score does not depend on `-U`.
9. **Fix D.**
   - Author and window-check the planted-regression profile; the shipped config lacks one.
   - Define "caught" as below the lower baseline run, on C1 or on the corrected C2.
   - For P07, name the reference fix and a stated ratio, or move P07/C3 out of F.1's stop condition into a reported, operator-judged observation.
   - Keep the P20/C2 check on the operator's machine, run with the corrected C2.
10. **Close the C1 gaps.**
    - Define partial credit as 0, with the cause recorded, when the harness returns no test status.
    - For items not from SWE-bench Verified, add an admission check that the held-back tests use only identifiers present in the starting state or named in the instruction. In Go, one unknown identifier voids the whole package's results.
    - Report C3 on matching partitions (code / test / docs) for both agent and reference.
