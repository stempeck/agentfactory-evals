# codebase-snapshot.md — verified ground truth for issue 2

Captured 2026-11-29 (UTC) from worktree `wt-7c41f0`, branch `af/rapid-soldesign-plan-7c41f0`,
HEAD `767ecc0`. Every block below is command output written by shell redirection.
This file is an index: read the real files for bodies. Paths under `/home/dev/af/agentfactory-evals/` outside the
worktree are factory-root runtime data, readable by ABSOLUTE path only (never `cd` there, never
`git -C` there).

**Privacy rule for every reader of this file (source.md C-SEED-4, C-INF-1):** `pro-data/` is
private. Nothing from it may be copied, quoted or summarised into any file under `.designs/`.
This snapshot records only that the paths the requirements name exist.

**Path shorthand used in the command lines below** (outputs show real paths):
`$ROOT` = `/home/dev/af/agentfactory-evals/.agentfactory/worktrees/wt-7c41f0` (this worktree, the repository root) ·
`$F` = `/home/dev/af/agentfactory-evals` (factory root) · `$S` = `$F/.agentfactory/store/formulas` ·
`$SK` = `$F/.claude/skills/perfeval-agent` · `$A` = `/home/dev/projects/agentfactory` (agentfactory source clone).

## Facts that supersede or sharpen the source's premises

Read this before the code sections. Each item is a checked fact that differs from, or pins down,
something the requirements state from memory. The section holding the evidence is in brackets.

1. **`tdd-implement` does not ship with open-source agentfactory.** AC-3.6 lists it as an
   implementing agent. No such formula exists in the installed store or in the source clone's
   `internal/cmd/install_formulas/`; the only mention is one code comment. Under AC-1.1 it is out of
   scope. The implementing formulas that do ship are `fable-implement`, `rapid-implement`,
   `fable-increment` and `rapid-increment`. [3, 6h]
2. **The SWE-bench harness interface is not what the source recalls (C-WE-C).** Version 5 (August
   2026) replaced the command line, removed `--namespace` and `--cache_level`, and requires dataset
   rows to carry `image`, `eval_script`, `log_parser` and `eval_type`. The verdict is not pass or
   fail: there are resolved, unresolved, empty-patch and error outcomes plus infrastructure-failure
   flags. Results are cached by run id. Per-test results are available, so the partial-credit score
   in C-WE-E2 is computable. [8a]
3. **SWE-bench needs Docker and prefers x86_64.** arm64 support is "experimental" and prebuilt
   images are x86_64. This machine is linux/arm64 with no Docker installed, and an Apple Silicon Mac
   is arm64. AC-1.4 requires Linux and macOS "without extra tools installed". [5, 7b, 8a]
4. **Every SWE-bench Verified issue predates every model under test** (created 2013 to 2023), and
   no public set found has issues newer than a mid-2026 training cutoff. Under C-WE-G such items may
   compare two profiles of one model only, and must be labelled. OpenAI stopped reporting Verified
   in February 2026 over flawed tests. [8a]
5. **The acting GitHub identity has admin on both real repositories**, and `agentfactory-evals`
   `main` has no ruleset and no branch protection. Any process holding this token can push to
   `main` of the public repository and open pull requests on `stempeck/agentfactory`. AC-1.3 forbids
   both for trials. `stempeck/agentfactory` `main` requires a pull request, with a repository-role
   bypass. [7c]
6. **agentfactory is AGPL-3.0; this repository is MIT.** AC-1.1 says this repository "contains no
   copy of agentfactory's source". Formula files are agentfactory source, so candidate formula
   versions (AC-7.2, AC-7.6) and "the formula text that ran" (AC-6.2) cannot be committed here as
   they stand. [6h, 7c]
7. **The push to the default branch is at line 315 of this build's formula, not 318 (C-T-13).** It
   is on the "Quick fix path" of step `preflight-tests`, taken only when tests fail on the default
   branch at the start of a run. [3a]
8. **`fable-implement` accepts its task in four forms, two of them plain text.** Step
   `load-context` takes a pull request, a GitHub issue link, a problem file path (L149) or inline
   requirements (L150); the last three are all MODE=issue, and its one variable is `issue`. This
   answers C-T-12's open question. The pull-request step at the end still needs a GitHub remote.
   (Corrected 2026-11-29: an earlier version of this item said no plain-text mode was found.)
   [3a; `investigation-notes.md`]
9. **This factory's tracked `factory.json` sets `max_worktrees` to 8**, not the default of 4 that
   C-T-14 states. [6c]
10. **Telemetry is on in this factory, and `af install --agents` turns it on** unless
    `--no-telemetry` is passed (C-T-15 says off by default). Tokenomics and the improvement hook are
    off; the fidelity gate is on. [4, 6d]
11. **Profiles already exist for four of the five rows in the source's table.** In the tracked
    `models.json` a profile is a flat map of environment variables: `opus-5-5` is `xhigh`,
    `opus-5-5-high` and `opus-5-5-medium` are the two lower levels, and `sonnet-5-5-high` exists.
    `fable-implement` is assigned `opus-5-5-high`, matching "today's setting". What does not exist:
    a no-formula row; any profile that sets `CLAUDE_CODE_SUBAGENT_MODEL` (the sub-agent factor in
    AC-4.1); any `low` profile; any Haiku profile (the "weakest available profile" of C-WE-D). [6c]
12. **All candidate models have a 1M-token window by default**, and each profile here sets
    `CLAUDE_CODE_MAX_CONTEXT_TOKENS` and an auto-compact window explicitly. The window check in
    C-T-8 reduces to comparing those two profile keys. [6c, 8b]
13. **`af telemetry compare` and `af sling` already carry the hold-constant machinery C-T-17
    names:** `af sling --input-digest`, and `compare --verify-input-digest`, `--before`, `--after`,
    `--surface`. `compare` needs five runs per arm. [4]
14. **`af sling` launches the agent in a tmux session**, and a formula instance ends with an
    `instance_end` record written by `af done`. ⚡ At snapshot time no `instance_end` record existed
    in this factory; one was written later the same day (`steps/rootcause-all.jsonl`), with keys
    that include `formula_digest` and `base_commit` and exclude `af_version`, `af_commit`,
    `checkout_commit` and `tokenomics_state`, which are on `instance_start` only. The input digest
    is recorded under the key `sling_digest`. (Updated 2026-11-29 from Fidelity Verifier B, rows
    19, 33 and 34.) [4, 6a, 6h; `verification-dimensions.md`]
15. **Fast mode on a subscription is paid from usage credits, not the subscription limit**, and can
    be forced off per session with `CLAUDE_CODE_DISABLE_FAST_MODE=1`. Request speed is visible in
    three places with two vocabularies: the OpenTelemetry `speed` attribute (`fast` or `normal`,
    documented); a `speed` key in each request's usage object in the session transcript (value
    `standard` in a transcript captured from Claude Code 2.1.221, at
    `$A/internal/statusline/testdata/transcript/recorded-real/main_excerpt.jsonl`); and a
    `fast_mode` boolean in the statusline payload. The transcript field is not confirmed for the
    2.1.322 installed here. (Corrected 2026-11-29: an earlier version said OpenTelemetry was the
    only place; Fidelity Verifier A, row 55.) [8b; `verification-elevation-gaps.md`]
16. **How Claude Code signals the usage limit to an unattended run is not documented** (no exit
    code or structured field). AC-2.3 depends on detecting it. [8b]
17. **A subscription token is outranked by any API key.** `CLAUDE_CODE_OAUTH_TOKEN` is the
    documented way to run on a subscription in a container; `ANTHROPIC_API_KEY` or
    `ANTHROPIC_AUTH_TOKEN`, if set to a value, take precedence and bill the API (AC-10.1). In this
    af-launched session both are empty strings and the session authenticates from
    `~/.claude/.credentials.json`. [6g, 8b]
18. **The requirements file is git-ignored on purpose.** Whether `source.md`, its verbatim copy,
    may be committed is an open question with the supervisor. Until answered it stays untracked.
    [2, source.md C-INF-2]

## 1. Package tree
The repository is greenfield: it holds no source code.

`$ cd $ROOT && find . -type f -name '*.go' -not -path '*/vendor/*' | head -200 | wc -l   # count of .go files`
```
0
```

`$ cd $ROOT && git ls-tree -r --full-tree HEAD --name-only   # every tracked file at HEAD`
```
.agentfactory/dispatch.json
.agentfactory/factory.json
.agentfactory/messaging.json
.agentfactory/models.json
.agentfactory/startup.json
.agentfactory/telemetry.json
.designs/2/design-refinement-progress.md
.designs/2/problem-summary-2.md
.gitignore
LICENSE
README.md
```

`$ cd $ROOT && git diff --name-only origin/main...HEAD   # what this branch adds to main`
```
.designs/2/design-refinement-progress.md
.designs/2/problem-summary-2.md
```

## 2. Module identity

`$ cd $ROOT && head -5 go.mod`
```
head: cannot open 'go.mod' for reading: No such file or directory
```
No `go.mod`, `package.json`, `pyproject.toml`, `Makefile`, `Dockerfile` or CI workflow exists:

`$ cd $ROOT && ls go.mod package.json pyproject.toml Makefile Dockerfile .github 2>&1`
```
ls: cannot access 'go.mod': No such file or directory
ls: cannot access 'package.json': No such file or directory
ls: cannot access 'pyproject.toml': No such file or directory
ls: cannot access 'Makefile': No such file or directory
ls: cannot access 'Dockerfile': No such file or directory
ls: cannot access '.github': No such file or directory
```
The tracked `.gitignore` is the Go template plus two project rules:

`$ cd $ROOT && grep -n -B1 -E '^(pro-data/|IMPLREADME.md)' .gitignore`
```
36-# Private production data: local only, must never reach the public remote
37:pro-data/
--
39-# Local working instructions: kept out of the public remote
40:IMPLREADME.md
```
Untracked-by-rule paths in the shared git dir (`.git/info/exclude`, non-comment lines):

`$ grep -v '^#' $F/.git/info/exclude`
```
.agentfactory/*
.runtime/
AGENTS.md
.claude/
```

## 3. Referenced formulas
Formula files live at `/home/dev/af/agentfactory-evals/.agentfactory/store/formulas/<name>.formula.toml` (factory root, outside the
worktree, untracked). 26 formulas are installed. The nine the requirements name:

```
fable-implement   EXISTS  lines=1343  bytes=56041   steps=32  79:formula = "fable-implement" 80:version = 1 
rapid-implement   EXISTS  lines=917   bytes=34326   steps=21  57:formula = "rapid-implement" 58:version = 1 
tdd-implement     DOES NOT EXIST (no file; 0 mentions in store/formulas, agents.json, .claude/skills)
fable-review      EXISTS  lines=1384  bytes=86872   steps=32  83:formula = "fable-review" 84:version = 1 
ultra-review      EXISTS  lines=927   bytes=40727   steps=16  110:formula = "ultra-review" 111:version = 1 
rootcause-all     EXISTS  lines=852   bytes=28510   steps=14  51:formula = "rootcause-all" 52:version = 1 
design-v7         EXISTS  lines=2186  bytes=108553  steps=17  88:formula = "design-v7" 89:version = 1 
design-plan-impl  EXISTS  lines=1262  bytes=57892   steps=16  66:formula = "design-plan-impl" 67:version = 1 
fable-increment   EXISTS  lines=2046  bytes=106093  steps=33  87:formula = "fable-increment" 88:version = 1 
```

`$ ls $S | sed 's/.formula.toml//' | tr '\n' ' ' | fold -s -w 150; echo   # all installed formulas`
```
design-plan-impl design-v3 design-v7 design fable-implement fable-increment fable-review fable-secure factoryworker gherkin-breakdown github-issue 
gpt-fable-review gpt-rootcause-all investigate lineage marketing-cycle mergepatrol minimalworker multi-agent rapid-implement rapid-increment 
rapid-soldesign-plan rapid-soldesign rootcause-all ultra-review web-design 
```

### 3a. fable-implement — complete step list (`line: id — title`)
```
 1. L87    load-context — Load context and verify assignment
 2. L177   branch-setup — Set up working branch
 3. L250   validate-contract — Validate design contract (if present)
 4. L276   preflight-tests — Verify tests pass on main
 5. L354   phase-0-intake — Phase 0: Intake — establish what was actually decided
 6. L396   gate-0-intake-complete — GATE 0: Intake complete
 7. L412   phase-1-claims-verification — Phase 1: Claims verification — the problem statement is a map drawn from memory
 8. L452   gate-1-claims-verified — GATE 1: Claims verified
 9. L474   phase-2-consumer-sweep — Phase 2: Consumer sweep — the listed files are a lower bound
10. L502   gate-2-consumer-map — GATE 2: Consumer map complete
11. L520   phase-3-parallel-investigation — Phase 3: Parallel investigation with consensus
12. L588   gate-3-consensus — GATE 3: Consensus achieved
13. L617   phase-4-decisions-on-record — Phase 4: Decisions on the record
14. L658   gate-4-no-open-decisions — GATE 4: No open decisions
15. L678   phase-5-pinning-tests-red — Phase 5: Pinning tests (RED) with rollback point
16. L717   gate-5-failing-tests-proven — GATE 5: Failing tests proven, failures attributed
17. L736   phase-6-implement-green — Phase 6: Minimal implementation (GREEN) with retry
18. L779   gate-6-target-tests-pass — GATE 6: Target tests pass
19. L794   phase-7-verify-wide-sideways — Phase 7: Verify wide, then sideways
20. L832   gate-7-suite-and-sideways — GATE 7: Suite green, failures classified, sideways match
21. L852   phase-8-blind-review — Phase 8: Blind review
22. L893   gate-8-blind-review-score — GATE 8: Blind review >= 8/10
23. L933   phase-9-clause-audit — Phase 9: Clause-by-clause spec audit
24. L956   gate-9-every-clause-confirmed — GATE 9: Every clause confirmed
25. L973   phase-10-evidence-report — Phase 10: Evidence report
26. L1009  gate-10-evidence-complete — GATE 10: Evidence complete and tagged
27. L1030  self-review — Self-review changes
28. L1066  run-tests — Run tests and verify coverage
29. L1120  self-verify — Verify implementation matches design contract (if present)
30. L1141  cleanup-workspace — Clean up workspace
31. L1214  prepare-for-review — Prepare work for review
32. L1243  submit-and-exit — Create PR and signal completion
```
Inputs and variables of fable-implement (`af formula show` is not used here because it needs a factory cwd; the TOML is quoted):

`$ grep -n -A8 '^\[vars' $S/fable-implement.formula.toml | cut -c1-160`
```
1339:[vars]
1340:[vars.issue]
1341-description = "The issue ID assigned to this agent"
1342-required = true
1343-source = "cli"
```
GitHub and push statements in fable-implement (count, then every match):

`$ grep -cE 'gh (issue|pr|api|repo) ' $S/fable-implement.formula.toml`
```
15
```

`$ grep -nE 'gh (issue|pr|api|repo) ' $S/fable-implement.formula.toml | cut -c1-150`
```
121:  SRC_BRANCH=$(gh pr view "$PR_NUM" --json headRefName --jq '.headRefName')
122:  gh pr view "$PR_NUM" --json title,body --jq '.title, .body'   # requirements
123:  gh pr diff "$PR_NUM"                                          # spec doc carried by the PR
132:  OUTLINE=$(gh pr diff "$PR_NUM" --name-only | grep -E '(^|/)implementation_plan_outline[.]md$' | head -1)
147:  **MODE=issue**. Fetch via `gh issue view <number> --repo <org/repo>` — including EVERY
148:  comment (`gh issue view <number> --comments`) — and extract requirements from it.
222:  SRC_BRANCH=$(gh pr view "$PR_NUM" --json headRefName --jq '.headRefName')
1188:  SRC_BRANCH=$(gh pr view "$PR_NUM" --json headRefName --jq '.headRefName')
1264:gh pr comment "$PR_NUM" --body "## fable-implement: implemented on this PR's branch
1283:merge acts on, so the block stops before `gh pr create` when it cannot derive it, re-reads it
1292:PR_URL=$(gh pr create --title "feat: {{issue}} (fable-implement)" \\
1311:    af mail send supervisor -s "HELP: gh pr create printed no PR URL" -m "{{issue}} ($ISSUE_URL): no PR to self-check or lock"
1314:  FIRST=$(gh pr view "$PR_URL" --json body --jq .body | head -1)
1317:  VIS=$(gh repo view "$PR_REPO" --json visibility --jq .visibility 2>/dev/null || echo PUBLIC)
1318:  if [ "$VIS" = PUBLIC ]; then gh pr lock "$PR_URL" || { af mail send supervisor -s "HELP: PR lock failed" -m "$PR_URL"; exit 1; }; fi
```

`$ grep -nE 'git push' $S/fable-implement.formula.toml | cut -c1-150`
```
315:git push origin {{default_branch}}
1195:  git push origin HEAD:"$SRC_BRANCH"
1197:  #   git pull --rebase origin "$SRC_BRANCH" && git push origin HEAD:"$SRC_BRANCH"
1199:  git push -u origin $(git branch --show-current)
```
The push to the default branch (L315) sits in step `preflight-tests` (L276-353), on its "Quick fix path" (L310-316). The requirements cite it as line 318; in this build it is line 315. Formula text is not pasted here: agentfactory is AGPL-3.0 and AC-1.1 forbids copying its source into this repository.
Input modes of step `load-context` (count, then lines):

`$ grep -c 'MODE' $S/fable-implement.formula.toml`
```
32
```

`$ grep -nE 'MODE=' $S/fable-implement.formula.toml | cut -c1-150`
```
115:  **MODE=pr**. The PR's branch is the shared work surface: you build ON it, push your
125:  **Phased-plan disambiguation (CRITICAL — MODE=pr only).** If the PR carries a reviewed
147:  **MODE=issue**. Fetch via `gh issue view <number> --repo <org/repo>` — including EVERY
149:- **Problem file path** (e.g., `IMPLREADME.md`, `bugs/issue-123.md`) → **MODE=issue**. Read it completely.
150:- **Inline requirements** (the bead description is the problem) → **MODE=issue**. Extract directly.
153:**MODE** (and **SRC_BRANCH** + **PR_NUM** when MODE=pr) for branch-setup, the fenced
154:sub-agent pastes (Phases 3 and 8), and finalization. If MODE=pr, verify SRC_BRANCH is
174:and the selected phase spec when MODE=pr), trust boundary understood, ready for branch setup."""
212:**4. MODE=pr — point your branch AT the PR head (do NOT sync to {{default_branch}}):**
220:  MODE=pr
224:  MODE=issue
232:Do NOT rebase onto origin/{{default_branch}} and do NOT merge {{default_branch}} in for MODE=pr — diverging or
233:rewriting the PR's history breaks the push-back. **If MODE=pr, skip action 5.**
235:**5. MODE=issue — sync with main:**
246:**Exit criteria:** MODE=pr → your branch points at the PR head (no main rebase);
247:MODE=issue → you're on a clean feature branch, rebased on latest main."""
1186:  MODE=pr
1190:  MODE=issue
1253:  MODE=pr
1256:  MODE=issue
1260:**MODE=pr — do NOT create a new PR.** Your commits are already on the input PR's
1279:**MODE=issue — create a pull request** whose body carries the Phase 10 evidence report
1337:**Exit criteria:** PR created (or PR comment posted for MODE=pr), `af done` signaled, agent done."""
```
Sub-agent launches and test runs named in fable-implement (counts only; read the file for text):

`$ f=$S/fable-implement.formula.toml; echo "'Agent tool' mentions: $(grep -c 'Agent tool' $f)   'sub-agent' mentions: $(grep -ci 'sub-agent' $f)   'af done' mentions: $(grep -c 'af done' $f)   'gate' in step titles: $(grep -ciE '^title = .*gate' $f)"`
```
'Agent tool' mentions: 0   'sub-agent' mentions: 4   'af done' mentions: 5   'gate' in step titles: 11
```

### 3b. Other named formulas
Step ids are not listed for the other seven formulas (first increment is `fable-implement`). To list them: `awk '/^id = /{print $3}' /home/dev/af/agentfactory-evals/.agentfactory/store/formulas/<name>.formula.toml`. All eight share the same four opening steps (`load-context, branch-setup, validate-contract, preflight-tests`) and the same closing steps (`self-review, run-tests, self-verify, cleanup-workspace, prepare-for-review, submit-and-exit`); `fable-increment` has the same 26 phase and gate steps as `fable-implement` plus `deliver-to-pr`.

## 4. Referenced CLI commands
`af` here is `af version v0.5.0-1-g54e6f11` at `/home/dev/.local/bin/af` (machine: Linux aarch64).

`af --help` lists these commands (names only): agents attach bead compact-handoff completion config containment-check dispatch dispatch-admit dispatch-retire done down fidelity formula gateway handoff help improvement install mail memory plugin prime quality recovery root sling statusline step subagent-observe telemetry tokenomics turn up watchdog 

`$ af sling --help`
```
Sling parses a formula TOML file, creates step beads with DAG
dependencies via bd, and launches an agent in a tmux session.

Specialist dispatch mode: when --agent names a specialist (an agent with a
formula field in agents.json), the agent's formula is instantiated with the
task injected as a variable and embedded in the bead description.

Formula succession: if a prior formula is still active in the target workspace,
sling errors and directs you to --reset. See USING_AGENTFACTORY.md "Formula
Succession" for details.

Examples:
  af sling --formula my-workflow --var issue=bd-42 --agent manager
  af sling --agent my-agent "implement issue #42"
  af sling --agent my-agent --bare

Usage:
  af sling [task] [flags]

Flags:
      --accept-window                          Launch despite a measured or recorded context-window shortfall (always prints the warning)
      --agent string                           Agent to dispatch to or launch
      --bare                                   Sling an --agent with no task, for a recurring or scheduled re-sling (creates no assignment bead)
      --formula string                         Formula name to instantiate
  -h, --help                                   help for sling
      --input-digest string                    SHA-256 (64 lowercase hex) of the frozen inputs this run is based on, recorded on the instance_start record
      --model string                           Per-agent model profile (or raw model id) from models.json — overrides the per-agent default for this launch
      --no-launch                              Create beads only, skip tmux session launch
      --persistent                             Keep session alive after formula completion (do not auto-terminate). !IMPORTANT! ONLY used in formulas instructions, not ad-hoc specialist dispatch. Use with caution: the session will not auto-terminate on formula completion.
      --reset                                  Force-reset target agent: close beads, remove worktree (even if dirty), clean all runtime state
      --skip-fitness af config models attest   Launch a non-loopback model profile without a fitness attestation (loud override; see af config models attest)
      --var stringArray                        Variable in key=val format (repeatable)
```

`$ af telemetry --help`
```
Toggle telemetry recording and export on or off, show current status,
render the local per-step timing table, query the backend for token usage, or
judge whether a change to the factory actually made a run cheaper.

  af telemetry on|off               switch factory-wide recording
  af telemetry status               gate state, config, and export posture
  af telemetry report               per-step latency for every agent
  af telemetry report --agent NAME  limit the table to one agent
  af telemetry report --instance ID limit the table to one formula instance
  af telemetry report --export      drain the local backlog to the backend first
  af telemetry band                 judge each closed step against what the
                                    factory has learned for it
  af telemetry usage                token usage and session metrics from the backend
  af telemetry usage --agent NAME   limit the query to one agent
  af telemetry usage --instance ID  limit the query to one formula instance
  af telemetry compare              did a change help? the verdict over two
                                    five-run arms
  af telemetry rebuild              rebuild the learned-data cache from the records
  af telemetry startup              the manager's and supervisor's startup turn at
                                    their first Stop

Timing comes from local records; usage comes from the backend, so usage is the
one verb that needs a reachable endpoint. It always exits 0 — read .state.

band computes "within baselines" rather than asserting it: every verdict is
derived at read time from the learned median and a stated tolerance, and none is
ever written onto a record — the band moves as the digest learns, so a stored
verdict would outlive the comparison it was made under. A step with no trusted
history reads no_baseline, which is neither a pass nor a failure.

compare is the only verb that claims a change worked; every other reading here is
a diagnostic. The bar is median(after) < min(before) over five runs per arm, and a
failed precondition voids rather than fails — fail is a claim about the
intervention, void is a claim about the comparison, and arms that were not held
fixed say nothing in either direction. It takes --formula, --surface, --before and
--after, and prints the null false-pass odds beside the verdict so nobody has to
look them up. See "How improvement is proven" in USING_TOKENOMICS.md.

rebuild reads every agent's records, so it ignores --agent: a per-agent cache
would be missing every other agent's runs of the same formula step.

startup first measures a pending startup turn that has reached its first Stop
(so it writes the measurement, and with telemetry on a startup_end record), then
reports the latest measurement of the manager and the supervisor, or of the one
--agent names, as "measured" or "no measurement". It sends no mail and always
exits 0.

Usage:
  af telemetry [on|off|status|report|band|usage|compare|rebuild|startup] [flags]

Flags:
      --after string                 compare: comma-separated instance ids of the after arm
      --agent string                 Limit the report to one agent
      --before string                compare: comma-separated instance ids of the before arm
      --export                       Drain the local backlog to the configured backend before rendering
      --fidelity string              compare: attested artifact fidelity, <instance_id>=<verified>/<inaccurate>, comma-separated
      --formula string               compare: the formula whose runs are being compared
  -h, --help                         help for telemetry
      --instance string              Limit the report to one formula instance
      --json                         Emit machine-readable JSON instead of the human table
      --surface string               compare: a (the formula changed) or b (the posture changed)
      --verify-input-digest string   compare: assert every run was slung with this input digest
```

For the commands below only usage and flags are kept; run `af <cmd> --help` for the prose (install 3.6 KB, tokenomics 2.9 KB, improvement 2.0 KB, fidelity 2.1 KB, watchdog 4.3 KB). What the prose establishes, each checked against the help text on 2026-11-29:
- `af install --init` initialises a factory; `--agents` regenerates and reinstalls every formula-derived agent by running `agent-gen-all.sh` then `quickstart.sh` from the source clone (`AF_SOURCE_ROOT`), stops all agents, turns telemetry recording ON unless `--no-telemetry`, and refuses to run inside an af-managed agent session. A cold start uses `quickdocker.sh`/`quickstart.sh` first.
- `af tokenomics on|off|status [--json]`: an umbrella toggle (`.agentfactory/.tokenomics` AND the `tokenomics` block of `startup.json`); off silences every mechanism. Switching off is an operator action; writes are logged to `.agentfactory/.tokenomics.log`.
- `af improvement on|off [--agent a]`: fires only when the factory toggle (`.agentfactory/.improvement-hook`) is on AND the agent's `continuous_improvement` flag is true; never seeded by `af install --init` (absent means off). A fired hook edits the agent's formula in `.agentfactory/store/formulas/`; `af install` overwrites that store copy on any byte difference.
- `af fidelity on|off|status [--agent a]`: a runtime grader on a Haiku model that evaluates each turn against the step contract after every Stop event; on by default; switching off is an operator action; per-agent log at `<agent>/.runtime/fidelity_log.jsonl`.

`$ af install --help 2>&1 | sed -n '/^Usage:/,$p'`
```
Usage:
  af install [role] [flags]

Flags:
      --agents                Regenerate and reinstall all formula-derived agents (runs agent-gen-all.sh then quickstart.sh)
  -h, --help                  help for install
      --init                  Initialize a new factory workspace
      --litellm               With --agents: also set up the gateway for running agents on OpenAI models (asks for your OpenAI API key the first time; see USING_LITELLM.md)
      --litellm-auth string   With --agents: choose the upstream auth mode for the LiteLLM gateway (api-key or codex-subscription); requires --litellm. Overrides the persisted gateway auth mode record and any inferred default.
      --no-build              With --agents: skip ONLY agent-gen-all.sh's duplicate rebuild — quickstart.sh always rebuilds the binary, so the embedded identity is never left stale
      --no-telemetry          With --agents: do not install an absent telemetry backend, and turn recording off (an installed backend still converges; without the flag, a successful redeploy turns recording on)
```

`$ af tokenomics --help 2>&1 | sed -n '/^Usage:/,$p'`
```
Usage:
  af tokenomics [on|off|status] [flags]

Flags:
  -h, --help   help for tokenomics
      --json   Emit the machine-readable status envelope instead of the human self-test
```

`$ af improvement --help 2>&1 | sed -n '/^Usage:/,$p'`
```
Usage:
  af improvement [on|off] [flags]
  af improvement [command]

Available Commands:
  complete    Finish a pending improvement session: validate, mail the verdict, tear down

Flags:
      --agent string   target a single agent's continuous_improvement flag
  -h, --help           help for improvement

Use "af improvement [command] --help" for more information about a command.
```

`$ af fidelity --help 2>&1 | sed -n '/^Usage:/,$p'`
```
Usage:
  af fidelity [on|off|status] [flags]

Flags:
      --agent string   scope the toggle to one agent's override instead of the whole factory
  -h, --help           help for fidelity
```

`$ af formula show --help 2>&1 | sed -n '/^Usage:/,$p'`
```
Usage:
  af formula show <name> [flags]

Flags:
  -h, --help   help for show
      --json   Emit JSON output (currently the only supported format) (default true)
```

`$ af watchdog --help 2>&1 | sed -n '/^Usage:/,$p'   # usage and flags only; the prose above them is 2.5 KB`
```
Usage:
  af watchdog [flags]

Flags:
  -h, --help                  help for watchdog
      --interval int          Polling interval in seconds (default 30)
      --silence-timeout int   Seconds of no output change before triggering recovery (default 300)
```

Not pasted (run `af <cmd> --help`): up (2.9 KB), down, memory, formula validate, formula agent-gen, dispatch, config, agents, step, turn, recovery, gateway, plugin, bead, done, handoff, quality.

`af telemetry compare`, `af telemetry report` and `af telemetry status` print the same help as `af telemetry` (4015 bytes each): they are arguments of one command, not sub-commands with their own flags.

### 4b. claude (Claude Code CLI) — flags relevant to an unattended run
`claude --help` is 22 KB; only the first line of each matching option is kept (count, then lines). `claude --version`: 2.1.322 (Claude Code).

`$ claude --help 2>&1 | grep -cE -- '^  (-[a-zA-Z], )?--(model|effort|print|output-format|permission-mode|dangerously-skip-permissions|settings|setting-sources|append-system-prompt|system-prompt|max-turns|fallback-model|session-id|resume|agents|mcp-config|strict-mcp-config|add-dir|bare|input-format|verbose|debug|no-session-persistence|max-budget-usd)[ <\\[]'`
```
23
```

`$ claude --help 2>&1 | grep -E -- '^  (-[a-zA-Z], )?--(model|effort|print|output-format|permission-mode|dangerously-skip-permissions|settings|setting-sources|append-system-prompt|system-prompt|max-turns|fallback-model|session-id|resume|agents|mcp-config|strict-mcp-config|add-dir|bare|input-format|verbose|debug|no-session-persistence|max-budget-usd)[ <\\[]' | cut -c1-150`
```
  --add-dir <directories...>            Additional directories to allow tool
  --agents <json-or-file>               JSON object defining custom agents, or
  --append-system-prompt <prompt>       Append a system prompt to the default
  --bare                                Minimal mode: skip hooks (those defined
  --dangerously-skip-permissions        Bypass all permission checks.
  -d, --debug [filter]                  Enable debug mode with optional category
  --effort <level>                      Effort level for the current session
  --fallback-model <model>              Enable automatic fallback to specified
  --input-format <format>               Input format (only works with --print):
  --max-budget-usd <amount>             Maximum dollar amount to spend on API
  --mcp-config <configs...>             Load MCP servers from JSON files or
  --model <model>                       Model for the current session. Provide
  --no-session-persistence              Disable session persistence - sessions
  --output-format <format>              Output format (only works with --print):
  --permission-mode <mode>              Permission mode to use for the session
  -p, --print                           Print response and exit (useful for
  -r, --resume [value]                  Resume a conversation by session ID or
  --session-id <uuid>                   Use a specific session ID for the
  --setting-sources <sources>           Comma-separated list of setting sources
  --settings <file-or-json>             Path to a settings JSON file or a JSON
  --strict-mcp-config                   Only use MCP servers from --mcp-config,
  --system-prompt <prompt>              System prompt to use for the session
  --verbose                             Override verbose mode setting from
```

## 5. Referenced file verification
```
EXISTS          /home/dev/af/agentfactory-evals/IMPLREADME.md  (requirements; git-ignored; absent from the worktree)
DOES NOT EXIST  /home/dev/af/agentfactory-evals/.agentfactory/worktrees/wt-7c41f0/IMPLREADME.md  (same file inside this worktree)
EXISTS          /home/dev/af/agentfactory-evals/pro-data  (seed data directory; git-ignored)
DOES NOT EXIST  /home/dev/af/agentfactory-evals/.agentfactory/worktrees/wt-7c41f0/pro-data  (seed data inside this worktree)
EXISTS          /home/dev/af/agentfactory-evals/pro-data/README.md  (named in the Seed data table)
EXISTS          /home/dev/af/agentfactory-evals/pro-data/manifest.json  (named in the Seed data table)
EXISTS          /home/dev/af/agentfactory-evals/pro-data/requirements-private-annex.md  (named in the Seed data table)
EXISTS          /home/dev/af/agentfactory-evals/pro-data/telemetry-records.tar.gz  (named in the Seed data table)
EXISTS          /home/dev/af/agentfactory-evals/pro-data/derived/runs.csv  (named in the Seed data table)
EXISTS          /home/dev/af/agentfactory-evals/pro-data/derived/requests.csv.gz  (named in the Seed data table)
EXISTS          /home/dev/af/agentfactory-evals/pro-data/transcripts/fable-implement  (named in the Seed data table)
EXISTS          /home/dev/af/agentfactory-evals/pro-data/derived/fable-implement-pull-requests.json  (named in the Seed data table)
EXISTS          /home/dev/af/agentfactory-evals/pro-data/factory-config  (named in the Seed data table)
EXISTS          /home/dev/af/agentfactory-evals/pro-data/recovery_log.jsonl.gz  (named in the Seed data table)
EXISTS          /home/dev/af/agentfactory-evals/.agentfactory/telemetry/steps  (step records directory, this factory)
DOES NOT EXIST  /home/dev/af/agentfactory-evals/.agentfactory/telemetry/steps/fable-implement.jsonl  (step records for fable-implement in THIS factory (it has not run here))
EXISTS          /home/dev/af/agentfactory-evals/.agentfactory/telemetry/steps/design-v7.jsonl  (step records for this agent)
EXISTS          /home/dev/af/agentfactory-evals/.claude/skills/perfeval-agent/SKILL.md  (the /perfeval-agent skill)
EXISTS          /home/dev/af/agentfactory-evals/.agentfactory/worktrees/wt-7c41f0/.claude/skills  (worktree symlink to the factory's skills)
EXISTS          /home/dev/.claude/projects  (Claude Code session transcripts root)
DOES NOT EXIST  /home/dev/af/agentfactory-evals/.agentfactory/worktrees/wt-7c41f0/docs/architecture/adrs  (ADR directory)
```
Container tooling on this machine (the place this design is being written, not the eval container):
```
docker   NOT INSTALLED
podman   NOT INSTALLED
nerdctl  NOT INSTALLED
colima   NOT INSTALLED
```

## 6. Referenced types, record formats and settings
The requirements name no functions or types. They name record formats and settings; their shapes
as found in this factory follow. **Field names only; values are not copied.**

### 6a. Step records — `.agentfactory/telemetry/steps/<agent>.jsonl`

`$ wc -l $F/.agentfactory/telemetry/steps/*.jsonl | sed 's|$F/||'`
```
   22 .agentfactory/telemetry/steps/design-v7.jsonl
    7 .agentfactory/telemetry/steps/manager.jsonl
   17 .agentfactory/telemetry/steps/rapid-soldesign-plan.jsonl
   24 .agentfactory/telemetry/steps/rootcause-all.jsonl
   70 total
```
Record shapes across all four step files: count, event, then the key set.

`$ cat $F/.agentfactory/telemetry/steps/*.jsonl | jq -r '.event + "  " + (keys|join(","))' | sort | uniq -c | fold -s -w 170`
```
      7 instance_start  
af_commit,af_version,agent,checkout_commit,event,formula,formula_digest,instance_id,model,model_source,session_id,step_id,step_seq,step_title,tokenomics_state,ts,v,verb,v
erb_ms,worktree_id
     11 session_start  
af_commit,af_version,agent,effort_level,event,formula,instance_id,model,model_source,session_id,step_id,step_seq,step_title,ts,v,verb,verb_ms,worktree_id
      3 startup_end  
agent,ctx_bound_tokens,ctx_tokens_used,event,formula,host_version,instance_id,model,model_source,session_id,step_id,step_seq,step_title,ts,v,verb,verb_ms,worktree_id
     15 step_end  
agent,cache_creation_tokens,cache_read_tokens,ctx_bound_tokens,ctx_observed_at,ctx_tokens_start,ctx_tokens_total,ctx_tokens_used,ctx_used_pct,cum_tokens,cum_tokens_delta,
duration_ms,effort_level,event,formula,gate_flags,host_version,in_tokens,instance_id,model,model_source,out_tokens,peak_ctx_tokens,repeat_reads,session_id,status,step_id,
step_label,step_seq,step_title,subagent_launches,think_tokens,think_tokens_est,ts,v,verb,verb_ms,workflow_launches,worktree_id
      6 step_end  
agent,cache_creation_tokens,cache_read_tokens,ctx_bound_tokens,ctx_observed_at,ctx_tokens_total,ctx_tokens_used,ctx_used_pct,cum_tokens,duration_ms,effort_level,event,for
mula,gate_flags,host_version,in_tokens,instance_id,model,model_source,out_tokens,peak_ctx_tokens,repeat_reads,session_id,status,step_id,step_label,step_seq,step_title,sub
agent_launches,think_tokens,think_tokens_est,ts,v,verb,verb_ms,workflow_launches,worktree_id
     21 step_start  
agent,ctx_observed_at,ctx_tokens_total,ctx_tokens_used,ctx_used_pct,cum_tokens,event,formula,instance_id,model,model_source,session_id,step_id,step_seq,step_title,ts,v,ve
rb,verb_ms,worktree_id
      7 step_start  agent,event,formula,instance_id,model,model_source,session_id,step_id,step_seq,step_title,ts,v,verb,verb_ms,worktree_id
```
No `instance_end` record exists in this factory yet (no formula instance has finished here). The event name is defined in the agentfactory source: see section 6h.

### 6b. Other telemetry files in this factory (key names only)

`$ ls $F/.agentfactory/telemetry/ $F/.agentfactory/telemetry/digest $F/.agentfactory/telemetry/prime_cost $F/.agentfactory/telemetry/views | sed 's|$F/||'`
```
.agentfactory/telemetry/:
digest
openobserve
openobserve.version
prime_cost
relaunch.sh
steps
views

.agentfactory/telemetry/digest:
design-v7.json
rapid-soldesign-plan.json
rootcause-all.json

.agentfactory/telemetry/prime_cost:
design-v7.json
manager.json
rapid-soldesign-plan.json
rootcause-all.json

.agentfactory/telemetry/views:
agent-model-step-tokens.json
derived-dollars.json
overhead-buckets.json
pricing.json
reconciliation.json
waterfall.json
zero-join-canary.json
```

`$ jq -c 'if type=="object" then (keys) else (.[0]|keys) end' $F/.agentfactory/telemetry/digest/design-v7.json | cut -c1-700`
```
["entries","v"]
```

`$ jq -c 'if type=="object" then (keys) else (.[0]|keys) end' $F/.agentfactory/telemetry/prime_cost/design-v7.json | cut -c1-700`
```
["agent","bytes","primes","session_id","tokens_est","updated_at"]
```

`$ jq -c 'if type=="object" then (keys) else (.[0]|keys) end' $F/.agentfactory/telemetry/views/pricing.json | cut -c1-500`
```
["_comment","af_decision_o4","currency","deliberately_absent","editing","keyed_by","models","provenance","rates_verified","unit","unknown_model_policy","verify_before_relying"]
```

### 6c. Tracked factory configuration (these six files ARE the repository's current content)

`$ cd $ROOT && cat .agentfactory/factory.json; echo; cat .agentfactory/telemetry.json; echo; cat .agentfactory/messaging.json; echo`
```
{
  "type": "factory",
  "version": 1,
  "name": "agentfactory-evals",
  "max_worktrees": 8
}

{
  "endpoint": "http://127.0.0.1:5080/api/default",
  "otlp_http_path_traces": "/v1/traces",
  "headers": { "Authorization": "file:.agentfactory/secrets/telemetry.auth" },
  "protocol": "http/json",
  "export_timeout_ms": 500,
  "resource_attributes_extra": {}
}

{"groups":{"all":["manager","supervisor"]}}
```
`models.json` — profile names, and the key set of each profile:

`$ cd $ROOT && jq -c 'keys' .agentfactory/models.json`
```
["agents","default","models"]
```

`$ cd $ROOT && jq -c 'to_entries[] | {(.key): (if (.value|type)=="object" then (.value|keys) else (.value|type) end)}' .agentfactory/models.json | cut -c1-400`
```
{"default":"string"}
{"models":["codex","codex-subscription","default","fable-5","fable-5-2","fable-5-2-high","fable-5-2-medium","lmstudio","opus-4-8","opus-5","opus-5-5","opus-5-5-high","opus-5-5-medium","sonnet-5-5","sonnet-5-5-high","sonnet-5-5-medium"]}
{"agents":["design","design-plan-impl","design-v3","design-v7","fable-implement","fable-increment","fable-review","factoryworker","gherkin-breakdown","github-issue","investigate","manager","mergepatrol","minimalworker","rapid-implement","rapid-increment","rapid-soldesign-plan","rootcause-all","ultra-review","web-design"]}
```
One profile, the default, and the profile assigned to the first-increment agent (`models.json` is tracked; read it for the rest):

`$ cd $ROOT && jq -c '{default, profile_opus_5_5_high: .models["opus-5-5-high"], profile_opus_5_5_medium: .models["opus-5-5-medium"], agent_fable_implement: .agents["fable-implement"], agent_design_v7: .agents["design-v7"]}' .agentfactory/models.json | fold -s -w 160; echo`
```
{"default":"default","profile_opus_5_5_high":{"ANTHROPIC_MODEL":"claude-opus-5-5","CLAUDE_CODE_AUTO_COMPACT_WINDOW":"500000","CLAUDE_CODE_EFFORT_LEVEL":"high","
CLAUDE_CODE_MAX_CONTEXT_TOKENS":"1000000"},"profile_opus_5_5_medium":{"ANTHROPIC_MODEL":"claude-opus-5-5","CLAUDE_CODE_AUTO_COMPACT_WINDOW":"500000","CLAUDE_COD
E_EFFORT_LEVEL":"medium","CLAUDE_CODE_MAX_CONTEXT_TOKENS":"1000000"},"agent_fable_implement":"opus-5-5-high","agent_design_v7":"fable-5-2-high"}

```
Every profile: name, model, effort level, sub-agent model, context bound (`-` = key absent). A profile is a flat map of environment variables.

`$ cd $ROOT && jq -r '.models | to_entries[] | [.key, (.value.ANTHROPIC_MODEL // "-"), (.value.CLAUDE_CODE_EFFORT_LEVEL // "-"), (.value.CLAUDE_CODE_SUBAGENT_MODEL // "-"), (.value.CLAUDE_CODE_MAX_CONTEXT_TOKENS // "-")] | @tsv' .agentfactory/models.json`
```
codex	gpt-5.6-sol	xhigh	-	1000000
codex-subscription	gpt-5.6-sol	xhigh	-	1000000
default	claude-opus-5-5	xhigh	-	1000000
lmstudio	qwen/qwen3.8-27b	medium	-	262144
fable-5	claude-fable-5	xhigh	-	1000000
fable-5-2	claude-fable-5-2	xhigh	-	1000000
fable-5-2-high	claude-fable-5-2	high	-	1000000
fable-5-2-medium	claude-fable-5-2	medium	-	1000000
opus-4-8	claude-opus-4-8	xhigh	-	1000000
opus-5	claude-opus-5	xhigh	-	-
opus-5-5	claude-opus-5-5	xhigh	-	1000000
opus-5-5-high	claude-opus-5-5	high	-	1000000
opus-5-5-medium	claude-opus-5-5	medium	-	1000000
sonnet-5-5	claude-sonnet-5-5	xhigh	-	1000000
sonnet-5-5-high	claude-sonnet-5-5	high	-	1000000
sonnet-5-5-medium	claude-sonnet-5-5	medium	-	1000000
```

`$ cd $ROOT && jq -r '[.models[] | keys[]] | group_by(.) | map("\(.[0]) x\(length)") | join("  ")' .agentfactory/models.json | fold -s -w 150   # every key used by any profile, with how many profiles use it`
```
AF_BACKEND_POOL_TOKENS x1  AF_DISABLE_PARALLEL_SUBAGENTS x3  ANTHROPIC_API_KEY x3  ANTHROPIC_AUTH_TOKEN x3  ANTHROPIC_BASE_URL x3  
ANTHROPIC_DEFAULT_FABLE_MODEL x2  ANTHROPIC_DEFAULT_HAIKU_MODEL x4  ANTHROPIC_DEFAULT_OPUS_MODEL x3  ANTHROPIC_DEFAULT_SONNET_MODEL x3  
ANTHROPIC_MODEL x16  API_FORCE_IDLE_TIMEOUT x1  CLAUDE_ASYNC_AGENT_STALL_TIMEOUT_MS x1  CLAUDE_CODE_ATTRIBUTION_HEADER x1  
CLAUDE_CODE_AUTO_COMPACT_WINDOW x11  CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC x1  CLAUDE_CODE_EFFORT_LEVEL x16  CLAUDE_CODE_MAX_CONTEXT_TOKENS x15  
CLAUDE_STREAM_IDLE_TIMEOUT_MS x1
```
Profile assigned to each agent (`models.json` `.agents`):

`$ cd $ROOT && jq -r '.agents | to_entries | map("\(.key)=\(.value)") | join("  ")' .agentfactory/models.json | fold -s -w 150`
```
design=fable-5-2-high  design-plan-impl=opus-5-5  design-v3=fable-5-2-high  design-v7=fable-5-2-high  fable-implement=opus-5-5-high  
fable-increment=opus-5-5  fable-review=opus-5-5  factoryworker=opus-5-5-high  gherkin-breakdown=opus-5-5  github-issue=opus-5-5  investigate=opus-5-5 
 manager=fable-5-2-high  mergepatrol=opus-5-5  minimalworker=opus-5-5  rapid-implement=opus-5-5-high  rapid-increment=opus-5-5  
rapid-soldesign-plan=opus-5-5  rootcause-all=opus-5-5  ultra-review=opus-5-5  web-design=opus-5-5
```
`startup.json` switches as tracked:

`$ cd $ROOT && jq -c '{fidelity, improvement, quality, telemetry, start_dispatch, tokenomics_enabled: .tokenomics.enabled, tokenomics_effort: .tokenomics.effort, tokenomics_efficiency: .tokenomics.efficiency, recovery_enabled: .recovery.enabled, step_context, agents}' .agentfactory/startup.json`
```
{"fidelity":"on","improvement":"off","quality":"off","telemetry":"on","start_dispatch":true,"tokenomics_enabled":"off","tokenomics_effort":"default","tokenomics_efficiency":"default","recovery_enabled":true,"step_context":{"bound_tokens":262144,"handoff_pct":75},"agents":["manager"]}
```
`startup.json` and `dispatch.json` — key structure:

`$ cd $ROOT && jq -c 'paths(scalars) | map(tostring) | join(".")' .agentfactory/startup.json | tr '\n' ' ' | fold -s -w 160; echo`
```
"agents.0" "fidelity" "improvement" "quality" "recovery.enabled" "recovery.context_threshold_pct" "recovery.context_advisory_pct" "recovery.confirm_ticks" 
"recovery.staleness_secs" "recovery.dark_grace_secs" "recovery.post_recovery_progress_secs" "recovery.progress_backstop_secs" 
"recovery.no_step_escalation_secs" "recovery.max_attempts" "recovery.attempt_window_secs" "recovery.rate_cap_max" "recovery.rate_cap_window_secs" 
"start_dispatch" "step_context.bound_tokens" "step_context.handoff_pct" "telemetry" "tokenomics.enabled" "tokenomics.budget" "tokenomics.thrift" 
"tokenomics.dispatch" "tokenomics.interview" "tokenomics.effort" "tokenomics.escalate" "tokenomics.efficiency" "tokenomics.efficiency_effort_level" 
"tokenomics.efficiency_thinking_share_pct" "tokenomics.efficiency_repeat_read_floor" "tokenomics.efficiency_max_relaunches" "tokenomics.admission_margin_pct" 
"tokenomics.learned_min_runs" "watchdog_agents.0" "watchdog_agents.1" "watchdog_agents.2" "watchdog_agents.3" "watchdog_agents.4" "watchdog_agents.5" 
"watchdog_agents.6" "watchdog_agents.7" "watchdog_agents.8" "watchdog_agents.9" "watchdog_agents.10" "watchdog_agents.11" 
```

`$ cd $ROOT && jq -c 'paths(scalars) | map(tostring) | join(".")' .agentfactory/dispatch.json | tr '\n' ' ' | fold -s -w 160; echo`
```
"trigger_label" "notify_on_complete" "mappings.0.labels.0" "mappings.0.source" "mappings.0.agent" "mappings.1.labels.0" "mappings.1.source" "mappings.1.agent" 
"mappings.2.labels.0" "mappings.2.source" "mappings.2.agent" "mappings.3.labels.0" "mappings.3.source" "mappings.3.agent" "mappings.4.labels.0" 
"mappings.4.source" "mappings.4.agent" "interval_seconds" "retry_after_seconds" "remove_trigger_after_dispatch" "workflows.0.label" "workflows.0.phases.0" 
"workflows.0.phases.1" "workflows.0.phases.2" 
```

### 6d. Factory switches (files at `/home/dev/af/agentfactory-evals/.agentfactory/`, one word each) ⚡
```
.fidelity-gate     on
.improvement-hook  off
.quality-gate      off
.statusline-gate   on
.telemetry-gate    on
.tokenomics        off
```
⚡ Dynamic — value as of snapshot time, will change.

### 6e. agents.json (factory root, untracked) — entry shape for the named agents

`$ jq -c 'keys' $F/.agentfactory/agents.json | cut -c1-300`
```
["agents"]
```

`$ jq -c '(.agents // .) as $a | ["fable-implement","rapid-implement","fable-review","design-v7"][] as $n | {($n): ($a[$n] | if type=="object" then with_entries(.value |= (if type=="string" then (.[0:60]) else . end)) else . end)}' $F/.agentfactory/agents.json | cut -c1-500`
```
{"fable-implement":{"type":"autonomous","description":"Fixed-checklist implementation formula built on the aviation","directive":"Run af prime to load formula context.","formula":"fable-implement"}}
{"rapid-implement":{"type":"autonomous","description":"## Overview\nLean, adaptive implementation workflow that clas","directive":"Run af prime to load formula context.","formula":"rapid-implement"}}
{"fable-review":{"type":"autonomous","description":"Deep residence-powered code review of a pull request built o","directive":"Run af prime to load formula context.","formula":"fable-review"}}
{"design-v7":{"type":"autonomous","description":"## Overview\nSub-agent-based design orchestration that captur","directive":"Run af prime to load formula context.","formula":"design-v7"}}
```

### 6f. /perfeval-agent skill — `/home/dev/af/agentfactory-evals/.claude/skills/perfeval-agent/`

`$ ls -la $SK | sed 's|$F/||'; find $SK -type f | sed 's|$F/||' | wc -l`
```
total 36
drwxr-xr-x  3 dev dev  4096 Nov 29 00:40 .
drwxr-xr-x 15 dev dev  4096 Nov 29 00:40 ..
-rw-r--r--  1 dev dev 20625 Nov 29 00:40 SKILL.md
drwxr-xr-x  2 dev dev  4096 Nov 29 00:40 scripts
2
```

`$ find $SK -type f -exec wc -c {} + | sed 's|$F/||'`
```
20625 .claude/skills/perfeval-agent/SKILL.md
78511 .claude/skills/perfeval-agent/scripts/perfeval.py
99136 total
```
Headings of `SKILL.md` with their line numbers (read the file for the text):

`$ grep -nE '^#{1,3} ' $SK/SKILL.md | cut -c1-150`
```
6:# Evaluate Agent Performance
15:## Setup
35:# copy <this skill's directory>/scripts/perfeval.py to $W (from macOS into a container:
36:#   COPYFILE_DISABLE=1 tar --no-xattrs -cf - -C <skill dir>/scripts perfeval.py | docker exec -i -u <user> <container> tar -C <W> -xf -)
45:# add --transcripts <dir> for each transcript backup root; a session in several roots counts once
68:## Hard rules
101:## Phases
108:# when the project is agentfactory itself, also --formula internal/cmd/install_formulas/$FORMULA.formula.toml
188:## The Verdict (phase 9)
212:## Applying a lever (phase 10, only when asked)
254:## Run model
278:## Anti-patterns
```
Where SKILL.md names what it reads (count, then matching lines):

`$ grep -cE 'telemetry/steps|telemetry report|transcript|payload|\.jsonl|formula' $SK/SKILL.md`
```
31
```

`$ grep -nE 'telemetry/steps|telemetry report --|projects/|payload' $SK/SKILL.md | cut -c1-190`
```
24:every measurement comes from there. `~/projects/<agentfactory>` is the agentfactory source that
31:for f in "$HOME"/af/*/.agentfactory/telemetry/steps/"$AGENT".jsonl; do      # several projects: most records wins
39:STEPS=$ROOT/.agentfactory/telemetry/steps/$AGENT.jsonl
43:$AF telemetry report --agent "$AGENT" --json > "$W/report.json"
124:$AF telemetry report --agent <child> --json > "$W/<child>.json"
219:  are the operator's (USING_AGENTFACTORY.md); never edit `~/projects/<agentfactory>`.
260:| The factory root is `~/af/<project>`; `~/projects/<agentfactory>` only installs af and generates agents | USING_AGENTFACTORY.md, "Directory layout" and "Batch regeneration" |
274:counted once at its final usage. Transcripts: `~/.claude/projects/<dir>/<session>.jsonl`, `<dir>`
290:| Measuring or editing in `~/projects/<agentfactory>` | The factory root is `~/af/<project>` |
```

### 6g. Claude Code session storage on this machine

`$ ls -d $HOME/.claude/projects 2>&1; ls $HOME/.claude/projects 2>/dev/null | wc -l   # project directories`
```
/home/dev/.claude/projects
12
```

`$ jq -c 'keys' $HOME/.claude/settings.json 2>&1 | cut -c1-400`
```
["skipDangerousModePermissionPrompt","theme"]
```

`$ jq -c '{cleanupPeriodDays, effortLevel, model, env: (.env // {} | keys)}' $HOME/.claude/settings.json 2>&1 | cut -c1-500`
```
{"cleanupPeriodDays":null,"effortLevel":null,"model":null,"env":[]}
```
Environment of an af-launched agent session (this one). Names of every `CLAUDE_CODE_*`, `ANTHROPIC_*` and `AF_*` variable; values are shown only for the settings a design needs and never for anything credential-like:

`$ env | grep -oE '^(CLAUDE_CODE_|ANTHROPIC_|AF_)[A-Z0-9_]*' | sort | tr '\n' ' ' | fold -s -w 150; echo`
```
AF_ACTOR AF_COAUTHOR_EMAIL AF_COAUTHOR_NAME AF_EFFORT_FORMULA AF_EFFORT_OBJECTIVE AF_EFFORT_STEP_LABEL AF_LAUNCH_KIND AF_ROLE AF_ROOT AF_SOURCE_ROOT 
AF_WORKTREE AF_WORKTREE_ID ANTHROPIC_AUTH_TOKEN ANTHROPIC_BASE_URL ANTHROPIC_DEFAULT_FABLE_MODEL ANTHROPIC_DEFAULT_HAIKU_MODEL 
ANTHROPIC_DEFAULT_OPUS_MODEL ANTHROPIC_DEFAULT_SONNET_MODEL ANTHROPIC_MODEL ANTHROPIC_SMALL_FAST_MODEL CLAUDE_CODE_CHILD_SESSION 
CLAUDE_CODE_DISABLE_AUTO_MEMORY CLAUDE_CODE_EFFORT_LEVEL CLAUDE_CODE_ENABLE_TELEMETRY CLAUDE_CODE_ENTRYPOINT CLAUDE_CODE_EXECPATH 
CLAUDE_CODE_MAX_CONTEXT_TOKENS CLAUDE_CODE_MESSAGING_SOCKET CLAUDE_CODE_MESSAGING_TOKEN CLAUDE_CODE_SESSION_ATTENDED CLAUDE_CODE_SESSION_ID 
CLAUDE_CODE_SUBAGENT_MODEL 
```

`$ for v in ANTHROPIC_MODEL CLAUDE_CODE_EFFORT_LEVEL CLAUDE_CODE_SUBAGENT_MODEL CLAUDE_CODE_MAX_CONTEXT_TOKENS CLAUDE_CODE_ENABLE_TELEMETRY CLAUDE_CODE_DISABLE_AUTO_MEMORY ANTHROPIC_BASE_URL AF_SOURCE_ROOT AF_ROOT AF_EFFORT_FORMULA AF_LAUNCH_KIND; do printf '%s=%s\n' $v "${!v-<unset>}"; done`
```
ANTHROPIC_MODEL=claude-fable-5-2
CLAUDE_CODE_EFFORT_LEVEL=high
CLAUDE_CODE_SUBAGENT_MODEL=
CLAUDE_CODE_MAX_CONTEXT_TOKENS=1000000
CLAUDE_CODE_ENABLE_TELEMETRY=1
CLAUDE_CODE_DISABLE_AUTO_MEMORY=1
ANTHROPIC_BASE_URL=
AF_SOURCE_ROOT=/home/dev/projects/agentfactory
AF_ROOT=/home/dev/af/agentfactory-evals
AF_EFFORT_FORMULA=
AF_LAUNCH_KIND=
```
Auth variables in this session, as lengths only (0 = set but empty, unset = absent). The session authenticates from the credentials file:

`$ printf 'ANTHROPIC_AUTH_TOKEN length=%s\nANTHROPIC_API_KEY length=%s\nCLAUDE_CODE_OAUTH_TOKEN %s\n~/.claude/.credentials.json %s\n' "${#ANTHROPIC_AUTH_TOKEN}" "${#ANTHROPIC_API_KEY}" "${CLAUDE_CODE_OAUTH_TOKEN+set}${CLAUDE_CODE_OAUTH_TOKEN-unset}" "$([ -f $HOME/.claude/.credentials.json ] && echo present || echo absent)"`
```
ANTHROPIC_AUTH_TOKEN length=0
ANTHROPIC_API_KEY length=0
CLAUDE_CODE_OAUTH_TOKEN unset
~/.claude/.credentials.json present
```
Credential-named keys in the tracked `models.json` hold no secret: three gateway profiles (`codex`, `codex-subscription`, `lmstudio`) set `ANTHROPIC_API_KEY` to an empty string and `ANTHROPIC_AUTH_TOKEN` to a `file:.agentfactory/secrets/…` reference or a placeholder word. Checked 2026-11-29.

### 6h. The agentfactory source clone on this machine — `/home/dev/projects/agentfactory/` (`AF_SOURCE_ROOT`)
This is the system under test, not this repository. It is a clone of the PUBLIC repository
`github.com/stempeck/agentfactory` (licence AGPL-3.0; this repository is MIT). The installed `af`
(`v0.5.0-1-g54e6f11`) is built from it. Index only: nothing here is pasted beyond names and line pointers.

`$ ls $A | tr '\n' ' ' | fold -s -w 150; echo`
```
AGENTS.md CHANGELOG.md CLAUDE.md CONTRIBUTING.md Dockerfile LICENSE Makefile README.md THIRD-PARTY-LICENSES USING_ADVISORYLOOPS.md 
USING_AGENTFACTORY.md USING_INTEGRATIONS.md USING_LITELLM.md USING_MEMORY.md USING_MODELS.md USING_PLUGINS.md USING_RECOVERY.md USING_TELEMETRY.md 
USING_TOKENOMICS.md af agent-gen-all.sh cmd docs go.mod go.sum hooks internal py quickdocker.sh quickdocker_test.go quickstart.sh web webui 
```

`$ head -5 $A/go.mod`
```
module github.com/stempeck/agentfactory

go 1.24.2

toolchain go1.27.4
```
Formulas that ship with it (`internal/cmd/install_formulas/`): count, then names. These are the agents in scope under AC-1.1.

`$ ls $A/internal/cmd/install_formulas | wc -l; ls $A/internal/cmd/install_formulas | sed 's/.formula.toml//' | tr '\n' ' ' | fold -s -w 150; echo`
```
26
design-plan-impl design-v3 design-v7 design fable-implement fable-increment fable-review fable-secure factoryworker gherkin-breakdown github-issue 
gpt-fable-review gpt-rootcause-all investigate lineage marketing-cycle mergepatrol minimalworker multi-agent rapid-implement rapid-increment 
rapid-soldesign-plan rapid-soldesign rootcause-all ultra-review web-design 
```
Every mention of `tdd-implement` in the clone (count, then lines):

`$ grep -rn 'tdd-implement' $A --include='*.toml' --include='*.md' --include='*.go' --include='*.json' 2>/dev/null | wc -l`
```
1
```

`$ grep -rn 'tdd-implement' $A --include='*.toml' --include='*.md' --include='*.go' --include='*.json' 2>/dev/null | sed 's|$A/||' | cut -c1-160`
```
internal/cmd/dispatch.go:849:// `Closes #N` / `Fixes #N`). factoryworker/tdd-implement/rapid-implement/
```
The skills that ship with it (`.claude/skills/`) are the 13 listed under the factory's `.claude/skills`, `perfeval-agent` among them.
Telemetry event names (`internal/telemetry/event.go`):

`$ grep -nE '^\s*Event[A-Za-z]+ += ' $A/internal/telemetry/event.go | cut -c1-120`
```
12:	EventInstanceStart = "instance_start"
13:	EventStepStart     = "step_start"
14:	EventStepEnd       = "step_end"
15:	EventInstanceEnd   = "instance_end"
16:	EventSessionStart  = "session_start"
17:	EventStartupEnd    = "startup_end"
21:	EventIntervention = "intervention"
```
Where `instance_end` is written and where `compare` voids (non-test Go; count then `file:line`):

`$ grep -rn --include='*.go' 'EventInstanceEnd' $A/internal $A/cmd | grep -v _test.go | sed 's|$A/||' | cut -c1-140`
```
internal/cmd/done.go:708:		ev.Event = telemetry.EventInstanceEnd
internal/telemetry/event.go:15:	EventInstanceEnd   = "instance_end"
internal/telemetry/protocol.go:160:		case EventInstanceEnd:
```

`$ grep -rln --include='*.go' -iE 'void' $A/internal/telemetry $A/internal/cmd 2>/dev/null | grep -v _test.go | grep -iE 'compare' | sed 's|$A/||'`
```
internal/cmd/telemetry_compare.go
```
Headings of the operator guides the requirements lean on (`line: heading`):

`$ grep -nE '^#{1,3} ' $A/USING_TELEMETRY.md | cut -c1-110`
```
1:# Using Agentfactory: Telemetry & Statusline
7:## Telemetry
25:### Turning it on
80:### Where the data goes
141:### Reading telemetry from the console
217:### Reading the data into a decision
237:### Is this run normal?
307:### Privacy
338:### If it isn't working
402:### Costs for non-Anthropic endpoints
413:## Session statusline
439:### Turning it on and off
449:### Choosing which elements are shown
472:### Upgrading an existing factory
478:### Reading the cost and token figures
487:### Color
504:## Troubleshooting
506:### Telemetry dashboard is empty
```

`$ grep -nE '^#{1,3} ' $A/USING_MODELS.md | cut -c1-110`
```
1:# Using Agentfactory: Model Profiles
18:## Model profiles and classes
61:### What else `af config models set` refuses
91:### One key tokenomics may lower: `CLAUDE_CODE_EFFORT_LEVEL`
```

`$ grep -nE '^## ' $A/USING_AGENTFACTORY.md | cut -c1-110`
```
13:## Prerequisites
23:## Setup container and install agentfactory alongside repo (the easy way)
42:## The Flow (per repository)
103:## Example: Setting Up myproject
116:## Quick Reference
449:## Formula-Driven Workflows
566:## Formula Succession
668:## Generating Specialist Agents from Formulas
805:## Important: One Factory Per Repo
809:## Feature Guides
824:## Troubleshooting
```
Container bootstrap (`quickdocker.sh`, `Dockerfile`) — usage lines and base image:

`$ grep -nE '^FROM |^USER |^ENV |^ARG ' $A/Dockerfile | cut -c1-140`
```
1:FROM ubuntu:24.04
3:ENV DEBIAN_FRONTEND=noninteractive
4:ENV TZ=UTC
22:ENV GO_VERSION=1.24.2
23:ENV GO_SHA256_AMD64="68097bd680839cbc9d464a0edce4f7c333975e27a90246890e9f1078c7e702ad"
24:ENV GO_SHA256_ARM64="756274ea4b68fa5535eb9fe2559889287d725a8da63c6aae4d5f23778c229f4b"
31:ENV PATH="/usr/local/go/bin:${PATH}"
```

`$ grep -nE '^# *(Usage|usage)|^ *--[a-z-]+\)|getopts|^usage\(\)' $A/quickdocker.sh | cut -c1-140`
```
11:# Usage:
390:        --shell)
394:        --web)
401:        --codex-auth)
423:        --platform) PLATFORM="$2"; shift 2 ;;
424:        --build-host) BUILD_HOST_ARG="$2"; shift 2 ;;
```

## 7. Dynamic values ⚡
⚡ Dynamic — every value in this section is as of snapshot time (2026-11-29 UTC) and will change.

### 7a. Live state of the issue and pull request numbers the source cites

`$ gh issue view 2 --repo stempeck/agentfactory-evals --json number,state,closedAt,title,labels,comments --jq '{number,state,closedAt,title,labels:[.labels[].name],comment_count:(.comments|length)}'`
```
{"closedAt":null,"comment_count":0,"labels":[],"number":2,"state":"OPEN","title":"Initial requirements"}
```

`$ gh pr view 1 --repo stempeck/agentfactory-evals --json number,state,mergedAt,title,headRefName --jq '{number,state,mergedAt,title,headRefName}'`
```
{"headRefName":"chore/track-factory-config","mergedAt":"2026-11-29T01:22:21Z","number":1,"state":"MERGED","title":"Track factory configuration under .agentfactory/"}
```

`$ gh pr list --repo stempeck/agentfactory-evals --state all --json number,state,headRefName,title --jq '.[] | [.number,.state,.headRefName,.title] | @tsv'`
```
1	MERGED	chore/track-factory-config	Track factory configuration under .agentfactory/
```

`$ gh issue list --repo stempeck/agentfactory-evals --state all --json number,state,title --jq '.[] | [.number,.state,.title] | @tsv'`
```
2	OPEN	Initial requirements
```
The source's P01-P20 are private pull requests named only in `pro-data/requirements-private-annex.md`; their state is not looked up and not recorded here (C-SEED-4).

### 7b. Installed versions of the tools the source names
```
af          af version v0.5.0-1-g54e6f11   (tag v0.5.0 + 1 commit; commit 54e6f11 exists in public stempeck/agentfactory, committed 2026-11-15)
claude      2.1.322 (Claude Code)
gh          gh version 2.103.2 (2026-10-23)
git         git version 2.43.0
go          go version go1.27.4 linux/arm64
python3     Python 3.12.3
node        v22.23.5
jq          jq-1.7
tmux        tmux 3.4
docker      NOT INSTALLED on this machine
swebench    NOT INSTALLED (pip package swebench)
machine     Linux 7.0.14-linuxkit aarch64; "Ubuntu 24.04.4 LTS"
```

### 7c. Governance of the repositories the design may write to

**`stempeck/agentfactory-evals`**
```
repo:        PUBLIC  mit  default=main  pushedAt=2026-11-29T01:28:07Z
rulesets:    (none)
rules on main: (none)
classic branch protection on main: Branch not protected (HTTP 404)
acting identity: login=stempeck permission=admin role=admin
```

**`stempeck/agentfactory`**
```
repo:        PUBLIC  agpl-3.0  default=main  pushedAt=2026-11-15T16:29:32Z
rulesets:    id=15951838 name=main-rules target=branch enforcement=active
rules on main: deletion, non_fast_forward, pull_request
classic branch protection on main: Branch not protected (HTTP 404)
acting identity: login=stempeck permission=admin role=admin
```
A 404 from the `protection` endpoint does not mean the branch is unprotected; rulesets are a separate system and are listed above.

`$ gh api user --jq '{login, type}'`
```
{"login":"stempeck","type":"User"}
```
Rulesets with their bypass actors (detail of each ruleset id listed above, if any):

`$ for R in stempeck/agentfactory-evals stempeck/agentfactory; do for id in $(gh api repos/$R/rulesets --jq '.[].id' 2>/dev/null); do gh api repos/$R/rulesets/$id --jq '{repo:"'$R'", id, name, enforcement, bypass_actors, rules:[.rules[].type]}' 2>&1 | cut -c1-400; done; done; echo '(end)'`
```
{"bypass_actors":[{"actor_id":5,"actor_type":"RepositoryRole","bypass_mode":"always"}],"enforcement":"active","id":15951838,"name":"main-rules","repo":"stempeck/agentfactory","rules":["deletion","non_fast_forward","pull_request"]}
(end)
```

## 8. External facts checked on the web (2026-11-29)

The source marks the SWE-bench interface "recalled, not checked; confirm it before building on it"
(C-WE-C, C-WE-E2), and several requirements rest on Claude Code behaviour. Two research agents
checked both against primary sources. Each line gives the fact and where it came from. Items they
could not confirm are marked NOT VERIFIED; do not design on those without checking again.
`GH/` = `https://github.com/SWE-bench/SWE-bench/blob/main/`. `CC/` = `https://code.claude.com/docs/en/`.

### 8a. SWE-bench evaluation harness

- **Package.** `swebench` on PyPI, Python >= 3.10; latest 5.0.2 (uploaded 2026-08-18). MIT licence (`GH/LICENSE`).
- **The interface changed in v5 (August 2026).** Current command: `swebench eval verified -p <predictions> --run-id <id> -j <workers>` (`GH/README.md`). Flags: `--gold`, `-p/--predictions`, `-r/--run-id`, `-i/--instance` (repeatable), `-s/--split`, `-j/--workers` (4), `-t/--timeout` (1800 s), `--task-repo`, `--modal`, `--report-dir` (`GH/swebench/cli/evaluate.py`).
- **The module form still exists** (`python -m swebench.harness.run_evaluation` with `-d/--dataset_name`, `-p/--predictions_path`, `-id/--run_id`, `-i/--instance_ids`, `--max_workers`, `-t/--timeout`, `--modal`), but `--namespace`, `--cache_level`, `--clean`, `--force_rebuild` and `--instance_image_tag` are gone. The repository's own `docs/guides/` still show the removed flags.
- **Prediction file.** `.jsonl` or `.json`; fields `instance_id`, `model_name_or_path`, `model_patch` (a unified diff). Every prediction id must exist in the dataset.
- **Output is not binary.** Per instance: `report.json`, `test_output.txt`, `run_instance.log`, `eval.sh`, `patch.diff`. Outcomes: resolved, unresolved, empty patch (not run), error (patch did not apply, timeout or container failure; no `report.json`), plus `infra_failure` and `ambiguous_failure` flags. Summary keys include `resolved_instances`, `unresolved_instances`, `error_instances`, `infra_failure_instances`, `empty_patch_instances`, `schema_version: 2` (`GH/swebench/harness/reporting.py`).
- **Per-test results exist**, so partial credit is computable: `report.json` holds `tests_status.FAIL_TO_PASS.{success,failure}` and the same for `PASS_TO_PASS` (`GH/swebench/harness/grading.py`). `resolved` is true only when every fail-to-pass and every pass-to-pass test passes. `tests_status` is absent when no test output could be parsed.
- **Output paths differ by version.** 5.0.2: `logs/run_evaluation/<run_id>/<model>/<instance_id>/` and `<model>.<run_id>.json` in the working directory. Unreleased main: `logs/evaluation/<run_id>/…/results.json`. Pin the version.
- **Results are cached by run id and instance id.** A second diff under the same run id returns the first verdict. Use a unique run id per trial.
- **The diff is graded in a fresh container**, not the agent's. It is applied with fallbacks (`git apply`, `--3way`, `--reject`, then `patch --fuzz=5`).
- **Requirements.** Docker is required (`GH/docs/faq.md`). Recommended: x86_64, 120 GB free disk, 16 GB RAM, 8 cores. "Support for `arm64` machines is experimental"; on Apple Silicon or other ARM, `--task-repo <checkout of SWE-bench/swe-bench-tasks>` builds images locally with Docker Buildx. Prebuilt images named in the dataset are x86_64. Cloud options: Modal (`--modal`) and `sb-cli` (needs an API key).
- **Dataset fields** (`SWE-bench/SWE-bench_Verified`, 500 rows): `instance_id, repo, base_commit, environment_setup_commit, version, created_at, difficulty, problem_statement, hints_text, patch, test_patch, FAIL_TO_PASS, PASS_TO_PASS, image, eval_script, log_parser, eval_type`. The last four are new in v5 and required by the harness; the older `princeton-nlp/` copies lack them.
- **Fix-time estimate.** Column `difficulty`: `<15 min fix` (194), `15 min - 1 hour` (261), `1-4 hours` (42), `>4 hours` (3).
- **Age.** Verified's issues were created between 2013-01-25 and 2023-08-07. All predate every model under test.
- **Published per-instance results of other systems.** `github.com/SWE-bench/experiments`, `evaluation/<split>/<date>_<model>/results/results.json`, with instance-id lists under `resolved`. 182 entries for Verified.
- **Dataset licence.** The Hugging Face cards for SWE-bench, Verified and Lite declare none: NOT VERIFIED. SWE-bench Multilingual declares MIT.
- **Custom instances are supported.** Either a local dataset file (`-d file.jsonl`; each row needs `instance_id, image, repo, version, FAIL_TO_PASS, PASS_TO_PASS, log_parser, eval_type, eval_script`, and the image must already hold the repository at its starting commit), or a task repository (`sweb.yaml` plus `tasks/<id>/{task.yaml, tests.json, problem_statement.md, gold.patch, test.patch, eval.sh, Dockerfile}`) run with `--task-repo`. `swebench dataset check` validates the tree.
- **Validity warning.** OpenAI stopped reporting Verified on 2026-02-23: in an audited subset of 138 problems, "at least 59.4% … have flawed test cases that reject functionally correct submissions".
- **Fail-only repositories** (some JavaScript ones) count a test missing from the log as a pass, which inflates a fail-to-pass share there.

Other sets of real issues with held-back tests:

| Set | Languages | Size | Newest issue seen | Licence | Evaluated with |
|---|---|---|---|---|---|
| SWE-bench Multilingual | Ruby, Rust, PHP, Java, Go, C, JS, TS, C++ | 300 items, 41 repos | 2025-03-12 | MIT | the same harness |
| SWE-bench-Live (Python) | Python | 1,888 full / 500 verified | 2025-09-02 | MIT | its own script |
| SWE-bench-Live/MultiLang | C, C++, Go, JS, Rust, Java, TS, C# | 1,077 | 2026-07-30 | MIT | its own script |
| SWE-rebench leaderboard | NOT VERIFIED (sampled rows are Python) | 860, monthly splits to 2026-03 | 2026-05-12 | CC-BY-4.0 | a fork of the old harness |
| SWE-bench Pro V2 | Go, Python, JS, TS | 642, 11 repos | NOT VERIFIED | repo MIT; dataset none stated | Harbor |
| Multi-SWE-bench | Java, TS, JS, Go, Rust, C, C++ | 1,632 | NOT VERIFIED | data CC0, code Apache-2.0 | its own harness |

Only SWE-bench-Live/MultiLang and SWE-rebench have issues from 2026, and neither runs on the
upstream harness. No public set found has issues newer than a mid-2026 training cutoff.

### 8b. Claude Code (CLI 2.1.322 on this machine)

- **Transcripts.** `~/.claude/projects/<project>/<session-id>.jsonl`, where `<project>` is the working directory with non-alphanumerics replaced by `-`. Sub-agent transcripts: `~/.claude/projects/<project>/<session-id>/subagents/agent-<id>.jsonl`. `CLAUDE_CONFIG_DIR` moves the root. The entry format "is internal to Claude Code and changes between versions" (`CC/sessions.md`, `CC/claude-directory.md`).
- **Retention.** Setting `cleanupPeriodDays`, default 30, minimum 1 (0 is a validation error); no "keep forever" value is documented. The sweep also removes a transcript's `subagents/` folder. That it runs at startup is NOT VERIFIED for transcripts. Documented way to keep them: copy them out, for example from a `SessionEnd` hook, which receives `transcript_path`.
- **Effort.** `CLAUDE_CODE_EFFORT_LEVEL` is documented and current: `low`, `medium`, `high`, `xhigh`, `max`. Precedence: that variable, then `/effort`, then `--effort`, then settings, then the model default. Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable take all five and default to `medium`. An unsupported level falls back to the highest supported one at or below it (`CC/env-vars.md`, `CC/model-config.md`).
- **Model.** Precedence: `/model`, `--model`, `ANTHROPIC_MODEL`, the `model` setting. Sub-agents: the per-call `model` parameter, the agent definition's `model`, `CLAUDE_CODE_SUBAGENT_MODEL`, then the main session's model; `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` overrides the first two (`CC/sub-agents.md`).
- **Fast mode.** Off for a session with `CLAUDE_CODE_DISABLE_FAST_MODE=1` ("this key can't turn it back on"). On a subscription it "is available via usage credits only and not included in the subscription rate limits". Available on Fable 5.2 and Opus 5.5, not Sonnet or Haiku. A fast request is identifiable by the OpenTelemetry `speed` attribute (`fast` or `normal`) on `claude_code.api_request`; no transcript field is documented (`CC/fast-mode.md`).
- **Authentication in a container on a subscription.** `claude setup-token` creates a one-year OAuth token, exported as `CLAUDE_CODE_OAUTH_TOKEN`. `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `apiKeyHelper` and the cloud-provider variables all outrank it, and with `-p` an API key "is always used when present", so one stray value bills the API. Credentials on Linux: `~/.claude/.credentials.json`; on macOS: the Keychain (`CC/authentication.md`).
- **Usage limit.** Messages: "You've hit your session limit", "You've hit your weekly limit", and model-specific forms; requests are blocked until the reset time shown. The exit code or any structured field for this stop in `-p` is NOT DOCUMENTED. `/usage` shows limits interactively; a non-interactive query is NOT DOCUMENTED (`CC/errors.md`).
- **Identifiers.** Whether transcripts contain account or organization ids is NOT DOCUMENTED (the source states they do). Account details live in `~/.claude.json`. Telemetry includes `user.account_uuid`, `user.account_id` (off with `OTEL_METRICS_INCLUDE_ACCOUNT_UUID=false`), and `organization.id` and `user.email` with no documented off-switch (`CC/monitoring-usage.md`).
- **Context window.** Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable 5.2 all have a 1M-token window by default; `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` forces 200K. Auto-compaction is on, at about 967K on 1M models (`CC/context-window.md`).
- **Headless.** `-p`, `--output-format text|json|stream-json`, `--permission-mode`, `--max-budget-usd` (documented as a limit on API calls; whether it caps a subscription session is NOT VERIFIED). `--bare` skips hooks and the retention sweep but accepts only API-key auth, so it cannot be used on a subscription. The CLI rejects skipping permissions as root; run as a non-root user and keep `~/.claude` on a volume (`CC/headless.md`, `CC/devcontainer.md`).
- **Telemetry.** `CLAUDE_CODE_ENABLE_TELEMETRY=1` with OTel exporters gives `claude_code.token.usage`, `claude_code.cost.usage` and the `claude_code.api_request` event (`model`, `cost_usd`, `duration_ms`, `input_tokens`, `speed`). Costs are client-side estimates (`CC/monitoring-usage.md`).

## Decision History

### ADRs
Search run in this repository:

`$ cd $ROOT && find docs/architecture/adrs -name 'ADR-*.md' -o -name 'adr-*.md' 2>/dev/null | wc -l; ls docs 2>&1`
```
0
ls: cannot access 'docs': No such file or directory
```
**No ADRs exist in this repository** (there is no `docs/` directory).

The system under test has 29 ADRs at `/home/dev/projects/agentfactory/docs/architecture/adrs/`. They bind
agentfactory, not this repository, but a design that drives `af` must not fight them. The ones
whose subject this design touches — title, status, and where the Decision is (read the file for the text):
```
ADR-015-formula-three-location-lifecycle.md
    title:  ADR-015: Three-location formula lifecycle with ordered sync
    status: Accepted
    Decision: L58-115
ADR-017-no-customer-repo-mutations.md
    title:  ADR-017: af infrastructure commands must not delete customer data
    status: Accepted
    Decision: L17-39
ADR-018-tests-never-disturb-running-factory.md
    title:  ADR-018: Tests must never disturb a running factory
    status: Accepted
    Decision: L89-153
ADR-019-no-container-recreation.md
    title:  ADR-019: af changes must never require recreating or destroying an existing factory container
    status: Accepted
    Decision: L49-80
ADR-020-explicit-agent-installation.md
    title:  ADR-020: Agent installation is explicit and customer-owned
    status: Accepted
    Decision: L32-53
ADR-022-memory-vault-holds-durable-cross-task-learnings.md
    title:  ADR-022: The memory vault holds durable cross-task learnings; ephemeral per-task and handoff state stays in mail and che
    status: Accepted (amended 2026-11-13 — the standing mark; see *Amendment* below)
    Decision: L26-48
ADR-026-most-secure-way-to-run-an-agent.md
    title:  ADR-026: agentfactory will be the de facto standard for running agents securely; its security is improved continuously a
    status: Accepted (ratified by the operator, 2026-10-25)
    Decision: L37-50
ADR-027-bootstrap-convergence-contract.md
    title:  ADR-027: every bootstrap run converges each installed component to its pin, and a required component that does not conve
    status: Proposed — pending operator ratification
    Decision: L20-87
ADR-028-starter-configs-derive-from-source-clone.md
    title:  ADR-028: Starter configs derive from the bootstrapping source clone; af ships no copy of them
    status: Proposed
    Decision: L25-92
ADR-029-prediction-and-observation-the-record-is-memory-not-an-authority.md
    title:  ADR-029: Prediction and observation; the record is memory, not an authority
    status: Proposed
    Decision: L25-39
```
First lines of the Decision of the three that most constrain an eval harness (verbatim, with true line numbers):

`ADR-015-formula-three-location-lifecycle.md:L59-66`
````

### Three locations, two sync directions, ordered

The formula data flows in two directions:

**Forward (source → consumers):**
```
Source (internal/cmd/install_formulas/)
````

`ADR-019-no-container-recreation.md:L50-57`
````

**No af change — architecture, feature, fix, or otherwise — may require recreating
or destroying an existing factory container, or depend on properties that can only
be set at container-creation time (published ports via `docker run -p` at
`quickdocker.sh:540-547`, baked-in `-e` env, network mode, mounts).** Any
capability added for an existing factory must work against an **already-running**
container, through runtime channels only (`docker exec`, host-side relays such as
`_web_bridge` at `quickdocker.sh:110-326`, files under the factory root), and must
````

`ADR-026-most-secure-way-to-run-an-agent.md:L38-45`
````

**As of this date, agentfactory is committed to being the most secure way to run an agent, and
to becoming, through continuous improvement, the de facto standard for running agents securely.
Every change keeps or strengthens every security control, and a capability that cannot be built
without weakening one is not built.**

Agents run under Claude Code's own harness controls: permissions, sandbox and hooks. The
protected controls include those enumerated in Context, from `internal/cmd/authority.go:101` to
````

### Prior Designs

`$ cd $ROOT && ls -la .designs/ && ls .designs/2/`
```
total 12
drwxr-xr-x 3 dev dev 4096 Nov 29 01:36 .
drwxr-xr-x 6 dev dev 4096 Nov 29 01:41 ..
drwxr-xr-x 2 dev dev 4096 Nov 29 01:43 2
codebase-snapshot.md
design-refinement-progress.md
problem-summary-2.md
source.md
```
**No prior designs found for this problem domain.** `.designs/` holds only `2/`, this design, which had no
`design-doc.md` or `source.md` before this run (checked in formula step 3).

### Recent Deliberate Changes

`$ cd $ROOT && git log --format='%h %ad %an | %s' --date=short -30`
```
767ecc0 2026-11-29 agentfactory-cli | chore(2): progress — agents dispatched
8feb0ed 2026-11-29 agentfactory-cli | chore(2): progress — problem summary and progress file created
bf413de 2026-11-28 stempeck | Updated models and startup settings
b5272dc 2026-11-28 Glenn Stempeck | Merge pull request #1 from stempeck/chore/track-factory-config
90bdc3d 2026-11-29 agentfactory-cli | Track factory configuration under .agentfactory/
e4cec5f 2026-11-28 stempeck | Included README.md
b1b016c 2026-11-28 stempeck | Added requirements file for initial requirements implementation
2634181 2026-11-28 stempeck | Add/udpate gitignore
6259021 2026-11-28 Glenn Stempeck | Initial commit
```

`$ cd $ROOT && git log --format='%h %s' -30 -- .gitignore README.md LICENSE .agentfactory/`
```
bf413de Updated models and startup settings
90bdc3d Track factory configuration under .agentfactory/
e4cec5f Included README.md
b1b016c Added requirements file for initial requirements implementation
2634181 Add/udpate gitignore
6259021 Initial commit
```

`$ cd $ROOT && git show --stat --format='%h %s' bf413de | cut -c1-120`
```
bf413de Updated models and startup settings

 .agentfactory/models.json  | 56 ++++++++++++++++++++++++++++++++++------------
 .agentfactory/startup.json |  8 +++----
 2 files changed, 46 insertions(+), 18 deletions(-)
```
The history is five commits. The deliberate choices in it that a design must respect:
- `90bdc3d` tracked six factory configuration files under `.agentfactory/` (they are otherwise excluded by `.git/info/exclude`). Model profiles and startup settings are therefore versioned in this repository.
- `bf413de` then changed those models and startup settings.
- `.gitignore` excludes `pro-data/` ("must never reach the public remote") and `IMPLREADME.md` ("kept out of the public remote").
- `README.md` states the public scope: only open-source agents; real issues with a merged fix and tests; no judge model; raw transcripts are not published.
