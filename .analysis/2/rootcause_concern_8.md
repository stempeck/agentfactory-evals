# Concern #8 Investigation: `fable-implement` can run against a throwaway remote with a fresh repository state per trial, without ever opening a pull request or issue on a real repository

**Investigated by**: Sub-agent
**Date**: 2026-11-29

Requirements under test: IMPLREADME.md 1.3 ("never opens a pull request or issue on a real
repository. Agents that open pull requests do so against a throwaway remote the project
provides"), C "Harness" ("start a run, wait for `instance_end`, and collect the diff"),
threats 12 ("The throwaway remote has to be a GitHub repository, and each item needs an issue
there. Whether the formula accepts a task as plain text instead is not known"), 13 ("can push
to the default branch on one of its paths (... line 318)"), 14 ("One agent name is one
session ... 4 worktrees by default") and 16 ("live `gh` queries", "output left by earlier
replays").

Sources: the installed formula `.agentfactory/store/formulas/fable-implement.formula.toml`
(called **F** below) and the open-source agentfactory at HEAD `54e6f11`, the same commit as the
installed `af v0.5.0-1-g54e6f11` (called **OSS** below, paths relative to its root).

## Verdict: VALIDATED

## Summary

The requirement can be met, but not the way the requirements document assumes, and not with
agentfactory's defaults. Three of its stated assumptions are wrong.

- **A plain-text task works.** `af sling --agent fable-implement "<text>"` turns the text into a
  local assignment bead (OSS `internal/cmd/sling.go:731-743`). The formula treats inline text
  as a supported input (F:4-7, F:150).
- **The throwaway remote does not have to be on GitHub.** Every git step works against a local
  bare repository, and so does af's default-branch detection
  (`detect_default_branch.go:52-64`, tested below). Only one formula command needs GitHub,
  `gh pr create` (F:1292), and a stub `gh` can stand in for it.
- **No item needs a GitHub issue.**

The risk is still real, for these reasons:

1. **Real `gh` refuses a non-GitHub remote.** Tested: "none of the git remotes configured for
   this repository point to a known GitHub host". Without a stub the last step cannot do what
   it says, so the run may never reach the `af done` that writes `instance_end`
   (OSS `done.go:704-708`).
2. **The out-of-the-box container setup points every run at a real repository.**
   `quickdocker.sh` will not continue without a GitHub token with `repo` and `read:org` scope
   (`quickdocker.sh:470-484`). It logs `gh` in and wires git credentials (`:625-635`), then
   clones the target repository from GitHub (`:644-647`). Every run would then push to that
   real repository and open its pull request there.
3. **`gh` can be pointed at a real repository from outside the formula.** An inherited
   `GH_REPO` re-targets it (tested). So does an `upstream` remote, which `gh` ranks above
   `origin` (tested; `cli/cli` `context/remote.go`).
4. **A task that merely mentions a GitHub issue link is treated as that issue.** F:1287 takes
   the first `https://github.com/<o>/<r>/issues/<n>` anywhere in the task. The run then reads
   the live issue with all its comments (F:146-148), which leaks hindsight (threat 16). It also
   writes `Resolves <o>/<r>#<n>` into the PR body and runs `gh pr view`, `gh repo view` and
   `gh pr lock` (F:1291-1318).
5. **The remote's default branch is the trial's starting state.** The formula runs
   `git fetch origin` and `git rebase origin/{{default_branch}}` (F:237-238), and `preflight-tests`
   checks out `origin/{{default_branch}}` (F:288). On one path it pushes to the default branch
   itself (F:315, not line 318 as cited; 318 is the follow-up rebase). That pushed commit then
   drops out of the formula's own `origin/<default>...HEAD` diffs (F:863, F:1038).

A throwaway GitHub repository is a poor fit for 1.3. Closed PRs stay readable, which leaks
earlier trials' output. It needs a write-scoped token in the container. And for items from
the private repository it contradicts G ("run only on the operator's machine").

## 5-Whys Analysis

### Why #1: Why might `fable-implement` be unable to run against a throwaway remote without touching a real repository?

It reaches outside the worktree in two ways: git commands against `origin`, and `gh` commands
against whatever repository `gh` works out from its environment.

Every `git push`:

| F line | Command | Path that runs it | Target |
|---|---|---|---|
| 315 | `git push origin {{default_branch}}` | `preflight-tests`, "Quick fix path" when tests fail on main | **default branch** of `origin` |
| 1195 | `git push origin HEAD:"$SRC_BRANCH"` | `cleanup-workspace`, MODE=pr | an existing PR's branch on `origin` |
| 1199 | `git push -u origin $(git branch --show-current)` | `cleanup-workspace`, MODE=issue | new feature branch on `origin` |

Every `gh` call:

| F line | Command | Runs when |
|---|---|---|
| 121-123, 132 | `gh pr view` / `gh pr diff` | MODE=pr (task contains `/pull/`) |
| 147-148 | `gh issue view <n> --repo <o/r>` and `--comments` | the task is a GitHub issue link |
| 222, 1188 | `gh pr view ... headRefName` | MODE=pr |
| 1264 | `gh pr comment` | MODE=pr |
| 1292 | `gh pr create` (no `--repo`) | **always in MODE=issue**, which includes inline text |
| 1314, 1317, 1318 | `gh pr view`, `gh repo view`, `gh pr lock` | only when `ISSUE_URL` is non-empty |

The formula never creates labels, never runs `gh issue create`, and never names another
repository except the one in an issue link. It never runs `gh auth`, but real `gh` needs
credentials for any of the calls above. The only gh-free path is MODE=issue with a task that
contains no `github.com/.../issues/N` link. On that path the only `gh` call is
`gh pr create` (F:1292).

### Why #2: Why did the requirements assume the remote must be on GitHub and each item needs an issue?

Because the formula's description leads with GitHub links ("a link to a GitHub issue, or a
link to a GitHub pull request", F:4-7), and production runs are started from GitHub labels
(`dispatch.json` maps `heal-implement` to `fable-implement`). The code does not need either.

- **Input variable.** The formula declares one variable, `issue`, required, from the command
  line (F:1339-1343). It is a bead id, read with `af bead show {{issue}}` (F:101).
- **Plain text becomes a bead.** For `af sling --agent fable-implement "<task>"`, sling creates
  an assignment bead with `Description: params.TaskDescription` and sets
  `cliVars["issue"] = iss.ID` (sling.go:731-743). The positional-text bridge at sling.go:773
  does not apply, because the formula has `[vars]`, not `[inputs]`.
- **The formula accepts inline text.** "Inline requirements (the bead description is the
  problem) → MODE=issue. Extract directly." (F:150).
- **`{{default_branch}}` is injected by sling.** It can be set with `--var default_branch=`
  (sling.go:799-800), or is detected by a read-only chain (detect_default_branch.go:52-73):
  1. `git symbolic-ref refs/remotes/origin/HEAD`
  2. `git ls-remote --symref origin HEAD`
  3. `gh repo view`

  The first two are "host-agnostic" (:59), so a local bare remote passes.
- **The worktree** is created with `git worktree add -b <branch>` from the factory root's HEAD
  (worktree/worktree.go:491-505). It needs no GitHub.
- **af itself calls `gh` in only two places:** the `af dispatch` daemon (`gh auth status`,
  `gh issue list`, `gh pr list`, label `gh ... edit`; dispatch.go:477-587), and the third
  default-branch fallback. The dispatch daemon only acts on `dispatch.json` `repos`, which is
  `[]` in this factory. `gh` appears in `integrationToolchainNames`
  (plugin_integration_install.go:102) only so that a plugin cannot shadow it; nothing requires
  `gh` to exist.

So threat 12's "has to be a GitHub repository" and "each item needs an issue there" are
assumptions the code does not support. Its "not known" (plain text) is now answered: yes.

### Why #3: Why can the requirement still not be met as written with what exists today?

There are four reasons.

**(a) Real `gh` cannot open a PR against a non-GitHub remote.** In a clone whose only remote is
a local bare repository, `gh repo view`, `gh pr list` and `gh pr view` all fail with "none of
the git remotes configured for this repository point to a known GitHub host" (test T4).
`gh pr create` uses the same remote resolution. I did not run it, because that would be a
`gh` write. The formula keeps going after a failed `gh pr create`: `PR_URL` is empty, the
`ISSUE_URL` block is skipped, and `af done` follows. But the step's exit criterion is "PR
created" (F:1337), the "Blocked on external" row says "Mail Supervisor for help, mark yourself
stuck" (F:51), and the fidelity gate is "on by default" and "evaluates each agent turn against
the current formula step's contract" (`af fidelity --help`). So the run is likely to stall or
take extra turns before `af done`. `af done` is the only writer of `instance_end`
(telemetry_compare.go:450; done.go:704-708), and it checks nothing about PRs (done.go only
has velocity guards, :149, :670). Whether the agent stalls is inferred, not observed. It would
make a trial fail for a reason that is not the agent's (threat 6).

**(b) agentfactory's container script makes `origin` a real repository with a write-scoped
token.** `quickdocker.sh` asks for "a GitHub Personal Access Token (PAT) with repo and read:org
scopes" and exits if none is given (:470-484). It runs `gh auth login --with-token` and
`gh auth setup-git` (:625-635), then `gh repo clone "$REPO_PATH"` (:647). Reused unchanged,
every trial's `git push -u origin` (F:1199) and `gh pr create` (F:1292) would land on that
real repository.

**(c) `gh` can be re-targeted away from `origin`.**
- With `GH_REPO=cli/cli` set and `origin` a local bare repository, `gh pr list` sent its
  GraphQL query to `{"owner":"cli","repo":"cli"}` (test T5). The help text: "`GH_REPO`:
  specify the GitHub repository ... for commands that otherwise operate on a local
  repository".
- With `origin` set to a throwaway GitHub URL and an `upstream` remote also present, `gh`
  queried `upstream` (test T6). The `gh` source ranks `"upstream"` 3, `"github"` 2,
  `"origin"` 1 and sorts highest first (https://raw.githubusercontent.com/cli/cli/trunk/context/remote.go).
- A starting state built by cloning the real repository and adding the throwaway remote
  beside it would therefore send `gh pr create` to the real repository.

**(d) Any GitHub issue link inside the task becomes the issue to resolve.** F:1287 extracts the
first `https://github[.]com/[^/ ]+/[^/ ]+/issues/[0-9]+` anywhere in the bead description, and
F:1288 halts if a link-shaped string is present but not extracted. Test T7: a synthetic task
that only mentions such a link gives `ISSUE_URL=<that link>` and
`CLOSES=Resolves <o>/<r>#<n>`. On that path load-context tells the agent to run
`gh issue view ... --comments` against the live issue (F:146-148). Those comments can include
the later fix, which is a hindsight leak (threat 16, "live `gh` queries"). The PR body then
references the real issue (F:1291-1293). Real issue texts, such as SWE-bench problem
statements, often contain such links.

### Why #4: Why does each trial need its own remote, and why is the default branch the risk?

Because the formula rebuilds its starting state from `origin`, not from the worktree it was
given:
- MODE=issue runs `git fetch origin` and `git rebase origin/{{default_branch}}` (F:237-238).
- `preflight-tests` checks out `origin/{{default_branch}}` (F:288).
- Blind review and self-review diff against `origin/{{default_branch}}` (F:863, F:1038, F:1057).

Whatever the remote's default branch holds is therefore the trial's real starting state. A
`git fetch origin` also brings in every branch on the remote, including branches pushed by
earlier trials (F:1199): "output left by earlier replays" (threat 16).

The default-branch push is real: F:310-319, "Quick fix path", `git push origin
{{default_branch}}` at **line 315**. Line 318 is `git rebase origin/{{default_branch}}`. The
push has been at line 315 in both versions of the file in OSS history (`2207cf5`, `bec32c5`;
test T2). The IMPLREADME's "line 318" is three lines off but right in substance. I did not
consult `pro-data/`.

This path is reachable on eval items. It fires whenever the full suite fails on the starting
commit, and many real repositories have failing or flaky tests that their held-back test lists
leave out. When it fires, two things go wrong:
- the remote's default branch moves, which corrupts the next trial unless the remote is
  thrown away;
- the "quick fix" commit becomes part of `origin/<default>`, so it drops out of the formula's
  own `origin/<default>...HEAD` diffs. A runner that collects the diff the same way under-reports
  the agent's change.

A local bare remote accepts the push unless it is guarded (test T3). I could not demonstrate
an `update` hook here because the scratchpad `/tmp` is mounted `noexec` (test T3b).

Threat 14 holds:
- sling refuses an agent that is already running (`"%s is already running; use --reset ..."`,
  sling.go:296-302);
- `MaxWorktrees: 4` is the default (config.go:130), enforced at worktree.go:475-481;
- this dev factory raises it to 8 (`.agentfactory/factory.json`).

Parallel trials therefore need several factories. Several factories sharing one remote would
collide on its default branch and branches. Per-trial remotes do not.

### Why #5 (root cause): Why is a throwaway GitHub repository not a safe way to meet 1.3?

1.3 never defines "real repository", and the rest of the document assumes GitHub (threat 12).
The text of 1.3 contrasts a "real repository" with "a throwaway remote the project provides",
so a throwaway GitHub repository is arguably allowed. In practice it is still a real GitHub
repository:

- **Earlier output stays readable.** As recalled, not checked, GitHub users cannot delete pull
  requests; they can only close them. The GitHub page on deleting issues covers issues only
  (https://docs.github.com/en/issues/tracking-your-work-with-issues/administering-issues/deleting-an-issue).
  One repository per item would keep every earlier trial's PR and diff readable through `gh`
  (threat 16). Only a fresh repository per trial avoids that.
- **It needs a write-scoped token in the container.** Creating a repository needs `repo`
  (private) or `public_repo` scope; deleting one needs `delete_repo`
  (https://docs.github.com/en/rest/repos/repos). A classic token with those scopes can also
  write to every real repository the account can reach, including this project's public
  repository and the private agentfactory repository.
- **Default-branch protection is not available on the free plan.** For private repositories
  on GitHub Free personal accounts it is not listed; "Protected branches" is listed under GitHub
  Pro (https://docs.github.com/en/get-started/learning-about-github/githubs-plans). So the
  F:315 push cannot be blocked server-side without a paid plan or an organization.
- **Rate limits are not the constraint.** The documented limits are "no more than 80
  content-generating requests per minute" and "no more than 500 ... per hour"
  (https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api). At tens
  of trials per cycle that does not bind.
- **It contradicts G for private items.** Items from the private agentfactory repository "run
  only on the operator's machine". Pushing their source to a throwaway GitHub repository breaks
  that.

**Root cause:** the requirements name GitHub as the throwaway remote and leave "real
repository" undefined. agentfactory's container script and `gh`'s resolution rules then default
to real GitHub targets. Nothing in agentfactory provides a non-GitHub throwaway remote or a
`gh` substitute. The project must build that boundary itself.

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| Installed formula equals both OSS copies | `sha256sum` | all three `f6ba250b…a15cd7`, 1343 lines |
| One variable, a bead id | F:1339-1343, F:101 | `[vars.issue] required = true source = "cli"`; `af bead show {{issue}}` |
| Inline text accepted | F:4-7, F:150 | "may contain inline requirements"; "Inline requirements ... → MODE=issue" |
| Plain text becomes an assignment bead | OSS sling.go:731-743 | `Description: params.TaskDescription` … `cliVars["issue"] = iss.ID` |
| Default branch can be pinned | OSS sling.go:799-800 | `if v, ok := cliVars["default_branch"]; ok { ... // operator override wins` |
| Detection works without GitHub | OSS detect_default_branch.go:53-64 | methods 1 and 2 are git-only; `gh repo view` is method 3 |
| Worktree cut from factory-root HEAD | OSS worktree/worktree.go:491-505 | `git rev-parse --abbrev-ref HEAD`; `git worktree add --quiet -b branch absPath` |
| Starting state taken from `origin` | F:237-238, F:288 | `git fetch origin`; `git rebase origin/{{default_branch}}`; `git checkout origin/{{default_branch}}` |
| Push to default branch | F:315 (318 is the rebase) | `git push origin {{default_branch}}` under "Quick fix path" |
| Feature-branch push | F:1199 | `git push -u origin $(git branch --show-current)` |
| PR always created in MODE=issue | F:1292 | `PR_URL=$(gh pr create --title "feat: {{issue}} (fable-implement)" ...` |
| Issue link anywhere is extracted | F:1287-1291 | `grep -oE 'https://github[.]com/[^/ ]+/[^/ ]+/issues/[0-9]+' \| head -1` |
| Live issue read with comments | F:146-148 | `gh issue view <number> --repo <org/repo>` … `--comments` |
| Writes only when an issue link is present | F:1309-1318 | `gh pr view`, `gh repo view`, `gh pr lock` inside `if [ -n "$ISSUE_URL" ]` |
| Diffs are against `origin/<default>` | F:863, F:1038 | `git diff origin/{{default_branch}}...HEAD` |
| `instance_end` written only by `af done` | OSS telemetry_compare.go:450; done.go:704-708 | "instance_end is written at exactly one site (done.go)"; `ev.Event = telemetry.EventInstanceEnd` inside `if vt.enabled` |
| `af done` does not check for a PR | OSS done.go:149, :670 | only `checkDoneVelocity` and `checkFormulaCompletionVelocity` |
| af calls `gh` only in dispatch and detection | OSS dispatch.go:477-587; detect_default_branch.go:67 | `gh auth status`, `gh issue list`, `gh pr list`, `gh … edit`; `gh repo view` |
| Dispatch watches no repositories here | `.agentfactory/dispatch.json` | `"repos": []` |
| Container script needs a `repo` token and clones from GitHub | OSS quickdocker.sh:470-484, 625-635, 644-647 | "with repo and read:org scopes"; `gh auth login --with-token`; `gh auth setup-git`; `gh repo clone "$REPO_PATH"` |
| `gh` remote priority | cli/cli `context/remote.go` (trunk) | `case "upstream": return 3`, `"github": 2`, `"origin": 1` |
| One session per agent; default 4 worktrees | OSS sling.go:296-302; config.go:130; worktree.go:475-481 | "is already running"; `MaxWorktrees: 4`; "at capacity" |
| Dev factory worktree cap | `.agentfactory/factory.json` | `"max_worktrees": 8` |
| Fidelity gate on by default | `af fidelity --help`, `af fidelity status` | "on by default"; `fidelity gate: on` |
| No OSS guide covers a non-GitHub remote | `grep` of USING_AGENTFACTORY.md and USING_ADVISORYLOOPS.md | no hits for throwaway, bare remote or `file://` |

## Tests Performed

All tests ran in the scratchpad (`…/scratchpad/c8/`) with throwaway git repositories, an empty
`GH_CONFIG_DIR` and a dummy `GH_TOKEN`. No `gh` write command was run, no real remote was
written to, and no factory state changed.

| Test | Command | Result |
|---|---|---|
| T1: formula copies identical | `sha256sum` / `diff -q` on F and both OSS copies | PASS: identical |
| T2: line of the default-branch push in history | `git -C $OSS show <c>:internal/cmd/install_formulas/fable-implement.formula.toml \| grep -n 'git push origin {{default_branch}}'` for both commits touching the file | `315` in `2207cf5` and `bec32c5`; IMPLREADME "line 318" not reproduced exactly; substance reproduced |
| T3: default-branch detection and pushes with a local bare remote | `git clone --bare seed remote.git; git clone remote.git factory`; `git symbolic-ref --short refs/remotes/origin/HEAD`; `git ls-remote --symref origin HEAD`; `git push origin main`; `git push -u origin agent/trial1` | PASS: `origin/main`; `ref: refs/heads/main HEAD`; push to main ACCEPTED and moved the remote's main; feature push ACCEPTED |
| T3b: `update` hook blocking main | write `remote.git/hooks/update` (rejects `refs/heads/main`), `chmod 755`, push | INCONCLUSIVE: "hook was ignored because it's not set as executable"; `/tmp` is `tmpfs ... noexec` here, not a git limit |
| T4: real `gh` with only a local remote | `gh repo view --json defaultBranchRef`, `gh pr list`, `gh pr view 1` | all: "none of the git remotes configured for this repository point to a known GitHub host" |
| T5: `GH_REPO` re-targets `gh` | `GH_REPO=cli/cli GH_DEBUG=api gh pr list` (local `origin`, dummy token) | query sent with `{"owner":"cli","repo":"cli"}`; `HTTP 401: Bad credentials`. Re-targeting confirmed |
| T6: `upstream` beats `origin` | `origin=https://github.com/example-org/throwaway-item.git`, `upstream=https://github.com/cli/cli.git`; `GH_DEBUG=api gh pr list` | query sent with `"owner":"cli"`, i.e. `upstream` |
| T7: issue link inside a plain-text task | F:1287-1291 logic on a synthetic text containing `https://github.com/example-upstream/widget/issues/4242` | `ISSUE_URL` = that link; `CLOSES=Resolves example-upstream/widget#4242`; text without a link gives an empty `ISSUE_URL` |
| T8: `af sling` surface | `af sling --help` | specialist dispatch `af sling --agent <a> "<task>"`; `--var`, `--model`, `--input-digest`, `--no-launch`, `--reset` |

## Conclusion

**VALIDATED.** The requirement can be met, but not as threat 12 frames it, and not with
agentfactory's defaults. How each sub-claim fared:

- **Holds:**
  - The formula opens a PR with `gh` on every MODE=issue run (F:1292).
  - It can push to the default branch (F:315; IMPLREADME's "318" is off by three).
  - Each trial needs its own repository state, because the formula rebases onto
    `origin/<default>` (F:237-238).
  - One session per agent name, and 4 worktrees by default (sling.go:296-302; config.go:130).
- **Does not hold:**
  - "has to be a GitHub repository": a local bare remote satisfies every git step and af's
    default-branch detection (T3; detect_default_branch.go:53-64).
  - "each item needs an issue there": a plain-text task is accepted (sling.go:731-743; F:150).
  - "whether the formula accepts a task as plain text ... is not known": it does.
- **New risks found:**
  - `quickdocker.sh` makes `origin` a real repository with a `repo`-scoped token.
  - `GH_REPO` and an `upstream` remote re-target `gh` (T5, T6).
  - An issue link in the task text triggers live issue reads and a `Resolves real#N` PR body
    (T7).
  - A default-branch push hides the "quick fix" from `origin/<default>...HEAD` diffs.
  - Without a `gh` substitute the final step may not reach `af done`, so no `instance_end`.
- **On 1.3:** a throwaway GitHub repository is arguably allowed by its text, but it cannot meet
  the hindsight requirement (closed PRs stay readable; recalled), needs a write-scoped token,
  and breaks G for private items. It should not be the design's choice.

What the design must do:

1. **One disposable local bare remote per trial.** Seed it with exactly the item's starting
   commit: a single branch as the default, the `HEAD` symref set, no tags, no other refs. Clone
   the trial factory from it so that `origin` is the only remote. No `upstream` or `github`
   remote, no GitHub URL anywhere in `git remote -v`. Also pass
   `--var default_branch=<branch>` (sling.go:799) rather than rely on detection.
2. **A stub `gh` first on `PATH` in the container, with no real `gh` reachable.** It handles
   `gh pr create`: record the title, body and head branch in the trial record, print a URL-like
   line, exit 0. Every other subcommand fails with a clear message and is logged, which also
   detects attempted "live `gh` queries" (threat 16). Inside the container, unset `GH_TOKEN`,
   `GITHUB_TOKEN`, `GH_REPO` and `GH_HOST`, skip `gh auth login` and `gh auth setup-git`, and
   preferably block egress to github.com and api.github.com. Do not reuse `quickdocker.sh`'s
   credential and clone steps (:470-484, :625-647). Keep `dispatch.json` `repos: []`.
3. **Plain-text tasks only.** Dispatch with `af sling --agent fable-implement "<task text>"`.
   Remove or rewrite every `github.com/<o>/<r>/issues/<n>` and `/pull/<n>` string in the text
   before dispatch, because F:1287 and the MODE=pr test (F:219) act on any such string.
4. **Collect the diff against the pinned starting commit, not `origin/<default>`.** After each
   trial, compare the bare remote's default-branch ref with the starting commit. If it moved
   (the F:315 path), record that against the trial and include those commits in the graded
   diff. Throw the remote away. Whether to also block such pushes with an `update` hook (which
   changes agent behaviour) or only record them is a design decision to write down.
5. **Treat completion as `instance_end` from `af done`, with telemetry on** (done.go:704-708;
   threat 15). The stub is what lets the final step reach `af done`. A trial that ends without
   `instance_end` because a `gh` call failed is invalid (threat 6), not a failure.
6. **Run parallel trials as separate factories, each with its own remotes**, within the
   one-session-per-agent rule and the worktree cap (default 4, here 8).
7. **If a GitHub throwaway is ever used instead**, it must be:
   - one fresh private repository per trial;
   - under a dedicated account whose token can reach nothing else;
   - targeted explicitly (`GH_REPO` or `gh repo set-default`);
   - deleted afterwards (`delete_repo` scope).

   Items from the private agentfactory repository are excluded under G. Record which path is
   used as part of the trial identity (5.5).

Not investigated here: `run-tests` runs `git checkout {{default_branch}}` (F:1089) inside a
worktree. That can fail when the default branch is checked out in the factory root. It is a
separate robustness question, not part of this concern.
