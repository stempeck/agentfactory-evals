# Concern #9 Investigation: A trial can be made free of hindsight (3.7, threat 16)

**Investigated by**: Sub-agent
**Date**: 2026-11-29

## Verdict: VALIDATED

## Summary

Requirement 3.7 ("a trial cannot see anything created after the item's starting state: no later
commits, pull requests, issues, or earlier trial output") is not met by anything agentfactory or its
stock container provides today. Each channel needs a control that the project must build, and for
one channel the requirements contradict each other. I enumerated nine channels and checked each one
against the formula, the OSS source at `54e6f11`, the live dev factory, throwaway git experiments
and read-only public network probes.

- **Git (a).** Truncation is achievable with plain git, but only by specific means. Several obvious
  techniques leave the future in the clone. These include a local-path clone, `git replace`, reset
  plus deleting refs, and af's own `git worktree add` from a full checkout. The formula's
  `git fetch origin` / `git rebase origin/<default>` also pulls back whatever the throwaway remote
  holds.
- **Network (b).** This is the channel that breaks the requirement. From inside an af-launched agent
  session I fetched the real fix of a SWE-bench Verified item, with its held-back test, from
  `api.github.com` without any credential. A server-side `WebSearch` returned the answer-key datasets
  in one call. PyPI serves 55 releases newer than the fix.
  - Scoping the `gh` token cannot close this: GitHub states that fine-grained tokens "always include
    read-only access to all public repositories", and unauthenticated reads work anyway.
  - A hostname egress allow-list cannot close it either. Threat 12 requires the throwaway remote to
    be a GitHub repository, so `github.com` has to be allowed, and that same host serves the
    upstream fix.
  - `WebSearch` runs on Anthropic's servers, so container egress rules do not reach it.
  - claude.ai connectors (`mcp__claude_ai_*`) appear in af agent sessions.
- **Factory state (c).** Earlier-trial output survives every af teardown verb: the memory vault,
  beads and mail, `.runtime`, telemetry and the tokenomics advisories, Claude Code transcripts under
  `~/.claude/projects`, and package caches. It is readable by the next trial. The vault even
  survives `af sling --reset`, and cross-agent vault reads are allowed.
- **No in-container control holds.** af's containment hook "never blocks". The stock image gives
  the agent user passwordless `sudo`.

The requirement can be met only by a per-trial isolation design built by this project:

- a fresh container and factory per trial;
- a truncated repository and remote;
- network denied except the model API;
- web tools and connectors denied in managed settings, with no `sudo`;
- a decision on GitHub itself: a local stand-in, a path-aware proxy, or detect-and-invalidate.

Training-data contamination (d) remains and cannot be controlled. It is noted only.

## 5-Whys Analysis

### Why #1: Why can a `fable-implement` trial see the future of its item today?

The trial runs with unrestricted reach: the git database of the factory checkout, the open
internet, the shared factory store and the shared Claude Code home. No control in agentfactory
narrows any of these.

- af launches every agent as `claude --dangerously-skip-permissions`
  (`internal/session/session.go:757`).
- The autonomous settings template denies exactly one tool, `AskUserQuestion`
  (`internal/claude/config/settings-autonomous.json:3-5`). The live agent that ran this
  investigation has the same settings (`permissions: {'deny': ['AskUserQuestion']}`).
- WebFetch and WebSearch could be loaded in this very af-spawned sub-agent session, and both
  worked: N5 and N6 below.
- The stock container is started with the default Docker network and full egress
  (`quickdocker.sh:600-609`). It is logged in with one operator PAT (`quickdocker.sh:625`), and that
  PAT becomes git's credential helper (`quickdocker.sh:635`).
- The live dev container's token is a classic PAT with the `repo` scope (`gh auth status`, scopes
  only).

### Why #2: Why doesn't the formula's own GitHub traffic stay inside the throwaway repository?

The formula never queries an upstream repository itself. Every call it makes is enumerated below,
and all target `origin` or the bead's issue or PR URL:

| Formula line (`store/formulas/fable-implement.formula.toml`) | Call | Hindsight exposure |
|---|---|---|
| 101, 218, 1184, 1226, 1251, 1286 | `af bead show {{issue}}` | the factory's bead store (channel c) |
| 106 | `af mail inbox` | mail beads left for this agent name, including by earlier trials |
| 121-123, 132, 222, 1188 | `gh pr view` / `gh pr diff` (MODE=pr) | the PR's later commits and comments |
| 147-148 | `gh issue view <n> --repo <org/repo>` **including EVERY comment** | issue comments posted after the starting state; Phase 0 (lines 357-360) makes "the latest owner decision" binding |
| 228 | `git fetch origin "$SRC_BRANCH"` | whatever the remote branch holds |
| 237-238 | `git fetch origin` then `git rebase origin/{{default_branch}}` (MODE=issue) | **every** branch on the remote, and the remote's default tip becomes the starting state |
| 315 | `git push origin {{default_branch}}` (preflight quick-fix) | moves the remote's default branch for every later trial (test T9) |
| 572 | Historian: `git log -S` | all history the clone holds |
| 1195, 1199 | `git push origin ...` / `git push -u origin <branch>` | leaves this trial's answer on the remote for later trials (test T8) |
| 1264, 1292, 1314, 1317, 1318 | `gh pr comment`, `gh pr create`, `gh pr view`, `gh repo view`, `gh pr lock` | write traffic; needs a token with write access to the throwaway repo |

The formula contains no `WebFetch`, `WebSearch`, `curl`, `gh api` or `gh search` (grep over the
whole file). The formula is therefore not the leak. The model is: Bash, WebFetch and WebSearch are
open to the main session and to every sub-agent. That includes the four parallel investigators
(lines 540-545), whose prompts say "Read the actual code. Do not guess."

### Why #3: Why can't a scoped `gh` token or an egress allow-list stop reads of the upstream?

GitHub serves both the throwaway remote and the upstream public repository, and public data needs no
credential.

- **No credential needed.** The item's fix PR, including the added test (the held-back test), came
  back from `api.github.com` with no token. So did a base...main compare showing 9,312 later
  commits (N1-N3).
- **Fine-grained tokens still read public repositories.** GitHub's token documentation states:
  "Tokens always include read-only access to all public repositories on GitHub." (from
  `https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens`,
  checked)
- **`github.com` cannot be left off an allow-list.** Threat 12 states: "The throwaway remote has to
  be a GitHub repository". `github.com` and `api.github.com` must therefore be allowed, and a
  hostname allow-list cannot tell `/<eval-owner>/<throwaway>` from `/<upstream>/<repo>`.
- **`gh` also uses GraphQL.** It reaches a single `/graphql` endpoint for `issue view`,
  `pr create` and `pr view` (recalled, not checked). A path filter cannot scope that without
  inspecting the request body.
- **A fork would share the upstream's objects.** GitHub states: "Git data from any repository in a
  network may be accessed from any repository in the same network." (from
  `https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/about-permissions-and-visibility-of-forks`,
  checked) A throwaway created as a fork of the upstream would therefore serve the fix commit
  itself.
- **A kept SHA identifies the upstream.** If the clone keeps the upstream base SHA,
  `gh search commits --hash <base>` finds the upstream repository and its forks. One hit was a
  third-party repository named after a SWE-bench Verified instance (N4).
- **The item id names the fix PR.** A SWE-bench instance id ends in the fix PR's number
  (`astropy__astropy-12907` is PR 12907, whose base SHA equals the item's `base_commit`; N2).
  Showing the item id to the agent hands it the fix PR's address.
- **WebSearch runs on Anthropic's servers.** The Claude Code tools reference says "WebSearch runs a
  query against Anthropic's web search backend" (`https://code.claude.com/docs/en/tools-reference`,
  checked). Container egress rules that must allow the model API cannot block it. One search
  returned the "SWE-bench_Verified_oracle" dataset and task registries naming the fix (N6).
- **Package registries carry the fix too.** Released versions of the item's own package that are
  newer than the fix contain it. PyPI lists 55 astropy releases uploaded after the fix merged (N7).
  This egress is also needed to provision the container (`USING_AGENTFACTORY.md:801` lists github,
  PyPI, npm and the Go proxy).
- **The answer key is public.** Under G, public items are committed to this public repository, so
  each item's reference patch can be fetched from `github.com` by any trial with egress. The
  SWE-bench answer keys are already public on Hugging Face (N0).

### Why #4: Why does earlier-trial output survive into the next trial, even with git and network handled?

af keeps durable per-factory and per-user state by design. Every teardown verb preserves it, and the
agent can read all of it.

**Memory vault (threat 1)**

- The vault lives at `<root>/.agentfactory/memory/<agent>/` (`internal/config/paths.go:72,82`).
- Its placement is chosen so that teardown cannot reach it (`paths.go:64-71`). It is "untouched by
  `af done`, `af down`, `af down <agent> --reset`, `af sling --agent <name> --reset`, worktree
  garbage collection" (`USING_MEMORY.md:34-36`).
- `af memory check --inject` is its own SessionStart hook
  (`settings-autonomous.json:86`, `USING_MEMORY.md:80-85`).
- Cross-agent reads are allowed: "Cross-agent READS are agent-allowed — memory is not secret
  between agents" (`internal/cmd/memory.go:458-461`), and `--all` reads every vault
  (`memory.go:124`). Emptying only the `fable-implement` vault is therefore not enough.

**Beads and mail**

- `af bead list --all` is described as "Show all beads (bypass agent scoping, include closed)"
  (`internal/cmd/bead.go:71`). Closed beads include earlier trials' completion notes, written at
  formula lines 1232-1237.
- Mail is stored as beads labelled `mail:true` in the same store (`internal/mail/mailbox.go:43-48`),
  `.agentfactory/store/issues.sqlite` (`internal/issuestore/mcpstore/lifecycle.go:157`).

**Shared runtime directory**

- `.runtime` is a symlink from every worktree to the factory root (`internal/worktree/worktree.go:56-60`).
- The worktree's `.factory-root` file names the factory root path (`worktree.go:515-518`; live
  worktree: `/home/dev/af/agentfactory-evals`).

**Telemetry and tokenomics (threat 2)**

- With tokenomics on, prime injects text computed from earlier runs: "Efficiency: prior runs of this
  step re-read %d files and generated about %d tokens across %d runs"
  (`internal/tokenomics/advisory.go:138-139`). The effort arm can also lower the level at launch
  (`USING_TOKENOMICS.md:147`).
- Tokenomics is off by default (`USING_TOKENOMICS.md:78`), but switching it on "is never gated"
  (`internal/cmd/tokenomics.go:44`). An agent can therefore turn it back on.
- The learned digest under `.agentfactory/telemetry/digest/` survives rotation
  (`USING_TELEMETRY.md:300`).

**Claude Code user scope**

- All agents run as one user, so `~/.claude/projects/<slug>/*.jsonl` holds every earlier session's
  full transcript. That includes diffs and the reasoning on the same item. The dev container holds
  39 such files across 12 project directories, some from other worktrees' agents. Any agent can
  read them with Bash.
- An af model profile cannot redirect `CLAUDE_CONFIG_DIR`. USING_MODELS.md states: "A profile cannot
  name `CLAUDE_CODE_PLUGIN_DIRS` or `CLAUDE_CONFIG_DIR`" (`USING_MODELS.md:78`, enforced at
  `internal/config/models.go:374`).
- Auto-memory is off only because `quickstart.sh:1766` exports
  `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`. A container the project builds itself must do the same.

**Caches and checkouts**

- The dev container has `~/.cache/{pip,go-build,gh}` and `~/go/pkg/mod`. They persist for the life
  of the container.
- The OSS agentfactory source tree sits at `~/projects/agentfactory` (`AF_SOURCE_ROOT`,
  `quickstart.sh:1798`). For items drawn from agentfactory's own history, that tree is a later
  snapshot of the code under test, if the open-source and private trees share the changed code.
  This is unverified here; the operator should check.

**Evals data in or near the container**

- IMPLREADME's seed-data table says `pro-data/` holds "The 20 implement pull requests with commits,
  reviews, review comments and linked issues" and the `fable-implement` transcripts. It lives "in
  the container the operator copies it into". A trial of a private-history item in that container
  can read the production fix, its review and the production agent's own transcript of the same
  task.
- The git-ignored raw-trial store (6.1, 6.2) holds earlier trials' transcripts. It is the same leak
  if it is mounted into the trial container.

### Why #5 (root cause): Why does no control exist for these, and why can't one be bolted on inside the container?

agentfactory is built as a production tool. Its design goal is the opposite of hindsight-freedom:
carry learnings forward (vault, digest, tokenomics) and give agents full GitHub and web reach. Its
guards inform; they do not enforce.

- The containment hook "is a containment guard, not a sandbox" and "ALWAYS exits 0 (ADR-007: hooks
  never block)" (`internal/cmd/containment.go:29-32`). This investigation triggered it on every
  scratchpad write, and it only printed advice.
- The stock image grants `dev ALL=(ALL) NOPASSWD:ALL` (`Dockerfile:54-57`). The live container
  confirms passwordless `sudo`.
- So any root-owned control placed inside the container can be removed by the agent itself, in
  bypass mode with no prompt. That includes managed-settings deny rules in
  `/etc/claude-code/managed-settings.d/`, iptables rules, and read-only mounts of factory state.
- af also rewrites the agent's project-level `.claude/settings.json` from an embedded template on
  every worktree creation, respawn and install (`internal/claude/settings.go:36-55`, called at
  `worktree.go:584`, `recovery.go:1135`, `install.go:772,1720`). A deny rule added there per trial
  is overwritten.

Finally, threat 12's assumption that the throwaway remote must be on GitHub conflicts with 3.7.
Allowing GitHub egress opens the upstream public repository and the project's own public item set.
Mechanical hindsight control therefore has to live outside the container and outside af: a
per-trial container and factory, host-level egress policy, and managed settings in a container
without `sudo`. The GitHub dependency has to be either replaced or filtered by request path and
body.

## Channel inventory (every channel, with whether a mechanical control exists)

| # | Channel | Exposure demonstrated | Control in af today | Mechanical control available to the project | Residual |
|---|---|---|---|---|---|
| a1 | Objects, refs, tags, notes, `refs/pull/*` in the clone | T1, T2: full and `--single-branch main` clones hold fix and later commits | none | clone with `--no-local --single-branch --no-tags` of a staging ref at the base (T3b), or an orphan commit of the base tree (T7); then `reflog expire --expire=now --all` and `gc --prune=now` | T7 drops legitimate pre-base history that the Historian's `git log -S` uses; T3b keeps the upstream SHAs, which identify the upstream (N4) |
| a2 | Local-path clone shortcut | T3a: `--single-branch --no-tags` from a local path still holds the fix objects (the object store is hardlinked) | none | always `--no-local` or `file://` | none once used |
| a3 | Reflog, `ORIG_HEAD`, `FETCH_HEAD`, packed-refs after reset or ref deletion | T5: after `reset --hard` and deleting every ref, the later object and a reflog entry remain, and `ORIG_HEAD` points to the future | none | expire reflog, remove `ORIG_HEAD`/`FETCH_HEAD`, `gc --prune=now` (T5 second half) | none |
| a4 | `git replace` as a hiding device | T6: the grafted log shows 1 commit; `GIT_NO_REPLACE_OBJECTS=1` shows all 5 | n/a | **not a control**; do not use | none |
| a5 | af worktree shares the factory checkout's git database | T4: `git log --all` from the worktree sees the fix; `git show <fix>:test_f` prints the held-back test | `git worktree add -b` from the factory root's HEAD (`worktree.go:491-505`) | the factory root itself must be the truncated repository | none |
| a6 | The remote (`origin`) | T3b: `git fetch origin main` and `git fetch origin <sha>` pull the future back; formula lines 237-238 fetch and rebase onto the remote's default branch | none | the throwaway remote must hold only the base, and be a fresh repository, not a fork (fork-network sharing, checked) | none |
| a7 | Earlier trials' pushes to a shared remote | T8: trial 2 sees `origin/trial1-solution` and its objects; T9: the preflight push (line 315) moves the default branch | none | one fresh remote per trial, or delete every non-base ref and restore the default branch after each trial, with branch protection on the default branch | GitHub PR, issue and cross-reference timeline entries of earlier trials stay unless the repository is per trial |
| b1 | Upstream public repository via `gh`, `git` or `curl` | N1-N3: fix PR, patch and held-back test fetched with no token | none | (i) no github.com egress: local bare remote plus a `gh` stand-in for the 9 subcommands above; or (ii) TLS-intercepting proxy filtering github.com by path **and** GraphQL body; or (iii) detect and invalidate: scan every transcript, sub-agent transcript and proxy log, and void the trial (as threat 6 does) | (i) contradicts threat 12; (ii) unbuilt and unverified; (iii) after the fact, but mechanical |
| b2 | Token scope | classic `repo` PAT in the stock flow (`quickdocker.sh:625`); fine-grained tokens still read every public repository (checked) | none | a fine-grained token limited to the throwaway repositories narrows writes and private reads (it keeps the agent away from the private agentfactory repository) | does not stop public reads |
| b3 | `WebSearch` (server-side) | N6: one search returns oracle datasets naming the fix | none (`settings-autonomous.json` denies only AskUserQuestion) | `permissions.deny: ["WebSearch"]`; "Deny rules block in every mode, including `bypassPermissions`" (`https://code.claude.com/docs/en/permission-modes`, checked) | none, provided the rule sits where the agent cannot edit it (see c9) |
| b4 | `WebFetch` | N5: this session fetched code.claude.com and docs.github.com | none | deny `WebFetch` or set `CLAUDE_CODE_DISABLE_WEB_FETCH=1` (tools reference, checked); egress block | none |
| b5 | claude.ai connectors (`mcp__claude_ai_*`) | they are listed in this af-spawned session | none | deny `mcp__*` (permissions docs: "`mcp__*` matches every MCP tool"); a `CLAUDE_CODE_OAUTH_TOKEN` login "can't ... fetch claude.ai connectors" (`https://code.claude.com/docs/en/iam`, checked) | none |
| b6 | Package registries and docs sites | N7: PyPI serves 55 later releases; registries reachable (N8) | none | build the environment while egress is on, then run trials with egress limited to the model API | for a repository whose tests need network, the item is inadmissible or needs a mirror pinned to the base date |
| b7 | This project's own public item set (G commits public items) | public github.com | none | same as b1 | none beyond b1 |
| c1 | Memory vault, all agents | survives every teardown verb; cross-agent reads allowed | `af memory` has no delete verb for agents | fresh factory root per trial, or remove `.agentfactory/memory/*` before each trial (an operator action outside the agent's reach); never set `AF_MEMORY_HOST_DIR` | none |
| c2 | Beads and mail (`issues.sqlite`) | `af bead list --all`; mail as beads | none | fresh factory root per trial | none |
| c3 | `.runtime`, telemetry steps, digest, tokenomics | shared across worktrees; advisory text from prior runs | tokenomics off by default, but an agent can turn it on | fresh factory root per trial; copy step records out to the eval store after the trial (6.2) | `af tokenomics on` is agent-allowed; detect by reading `.tokenomics.log` |
| c4 | Earlier worktrees | 4 live worktrees, readable by path | none | fresh factory per trial | none |
| c5 | `~/.claude/projects` transcripts, `history.jsonl`, user `skills/` and `CLAUDE.md`, auto-memory | 39 transcripts readable | none; a profile cannot set `CLAUDE_CONFIG_DIR` | fresh container (or fresh `HOME`) per trial; keep `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` | none |
| c6 | Package and build caches, `/tmp` | `~/.cache/pip`, `~/go/pkg/mod`, `/tmp` tmpfs live for the life of the container | none | fresh container per trial from an image built at the base | none |
| c7 | `pro-data/`, the eval raw store, the evals checkout | IMPLREADME says pro-data holds the PRs, reviews and production transcripts and lives in "the container the operator copies it into" | none | never mount pro-data or the raw store into a trial container; copy raw material out after each trial | private-history items need a separate trial container from the one pro-data lives in |
| c8 | Installed agentfactory source tree (`AF_SOURCE_ROOT`) | `~/projects/agentfactory` present | needed by af | for items from agentfactory's own history, run with an af build whose source does not contain the change, or keep the source out of the agent's reach (whether af runs without it is unverified) | operator should check whether the open-source tree contains post-base code of private items |
| c9 | Any in-container control | passwordless `sudo` (`Dockerfile:54-57`); containment never blocks | none | trial container without `sudo`; egress policy on the host or Docker network; managed settings root-owned | none if built so |
| d | Model training data | n/a | n/a | none: G's newer-than-cutoff rule and labelling, covered by another concern | cannot be controlled, only labelled |

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| af launches agents in bypass mode | `internal/session/session.go:757` | `claude := "claude --dangerously-skip-permissions"` |
| Only AskUserQuestion is denied | `internal/claude/config/settings-autonomous.json:3-5`; live agent `.claude/settings.json` | `"deny": ["AskUserQuestion"]` |
| af overwrites the project-level settings on create, respawn and install | `internal/claude/settings.go:36-55`; `worktree.go:584`, `recovery.go:1135`, `install.go:772,1720` | `return os.WriteFile(settingsPath, data, 0644)` from the embedded template |
| Containment informs and never blocks | `internal/cmd/containment.go:29-32` | "ALWAYS exits 0 (ADR-007: hooks never block). It is a containment guard, not a sandbox" |
| Agent user has passwordless sudo | `Dockerfile:54-57`; `sudo -n true` live | `dev ALL=(ALL) NOPASSWD:ALL` |
| Stock container has full egress and one PAT as git credential | `quickdocker.sh:600-609, 625, 635` | `docker run -dit ...` with no network flag; `gh auth login --with-token`; `gh auth setup-git` |
| Worktree is a `git worktree add` of the factory checkout | `internal/worktree/worktree.go:491-505` | `exec.Command("git", "worktree", "add", "--quiet", "-b", branch, absPath)` |
| Worktree links to shared factory state | `worktree.go:56-60, 515-518` | `.claude/skills`, `.runtime`, `.agentfactory/AGENTS.md`; `.factory-root` holds the factory root path |
| Vault survives teardown and reset | `USING_MEMORY.md:34-36`; `internal/config/paths.go:64-72` | "untouched by `af done`, `af down`, ... `af sling --agent <name> --reset`" |
| Vault injected at every session start | `settings-autonomous.json:86`; `USING_MEMORY.md:80-85` | `af memory check --inject` as its own SessionStart entry |
| Cross-agent vault reads allowed | `internal/cmd/memory.go:458-461, 124` | "Cross-agent READS are agent-allowed — memory is not secret between agents" |
| All beads, including closed ones, are listable | `internal/cmd/bead.go:71` | `"Show all beads (bypass agent scoping, include closed)"` |
| Mail lives in the bead store | `internal/mail/mailbox.go:43-48`; `mcpstore/lifecycle.go:157` | `Labels: []string{"mail:true"}`; `issues.sqlite` |
| Tokenomics injects prior-run figures; ON is agent-allowed | `internal/tokenomics/advisory.go:138-139`; `internal/cmd/tokenomics.go:44`; `USING_TOKENOMICS.md:78` | "prior runs of this step re-read %d files..."; "switching ON is never gated"; "Off is the default" |
| A profile cannot isolate the Claude config dir | `USING_MODELS.md:78`; `internal/config/models.go:374` | "A profile cannot name `CLAUDE_CODE_PLUGIN_DIRS` or `CLAUDE_CONFIG_DIR`" |
| Auto-memory off only through quickstart's shell config | `quickstart.sh:1766` | `export CLAUDE_CODE_DISABLE_AUTO_MEMORY="${CLAUDE_CODE_DISABLE_AUTO_MEMORY:-1}"` |
| af source tree present in the container | `quickstart.sh:1798`; `~/projects/agentfactory` (154 commits) | `export AF_SOURCE_ROOT="$SCRIPT_DIR"` |
| Provisioning needs broad egress | `USING_AGENTFACTORY.md:801` | needs `github.com`, PyPI, the npm registry, the Go module proxy and others |
| Formula fetches, rebases on, and pushes to `origin`; reads every issue comment | formula lines 147-148, 228, 237-238, 315, 357-360, 1199 | see the table under Why #2 |
| Formula has no web or upstream calls of its own | grep over the formula | no `WebFetch`, `WebSearch`, `curl`, `gh api` or `gh search` |
| Fine-grained tokens always read public repositories | GitHub docs (checked) | "Tokens always include read-only access to all public repositories on GitHub." |
| Fork networks share git data | GitHub docs (checked) | "Git data from any repository in a network may be accessed from any repository in the same network." |
| Deny rules hold in bypass mode | `https://code.claude.com/docs/en/permission-modes` (checked) | "Deny rules block in every mode, including `bypassPermissions`." |
| Bash deny patterns do not stop network use | `https://code.claude.com/docs/en/permissions` (checked) | "using WebFetch alone doesn't prevent network access. If Bash is allowed, Claude can still use `curl`, `wget`..."; points to the sandbox network allow-list |
| WebSearch is server-side | `https://code.claude.com/docs/en/tools-reference` (checked) | "WebSearch runs a query against Anthropic's web search backend" |
| Connector tools reach Claude Code | permissions docs (checked); this session's tool list | "Tools from connectors Claude Code fetches itself appear as `mcp__claude_ai_<server>__<tool>`" |
| IMPLREADME places pro-data, which holds production PRs and transcripts, in the operator's container | IMPLREADME, "Seed data" table and Environment | "The 20 implement pull requests with commits, reviews, review comments and linked issues"; "in the container the operator copies it into" |

## Tests Performed

Git tests ran in a throwaway repository: `bash <scratchpad>/c9/scripts/trunc_test.sh <scratchpad>/c9/git`,
git 2.43.0. The upstream has A, B (base), C (fix plus test), D (later), tags v1@B and v2@D, branch
`fix`@C, a note on D, `refs/pull/1/head`@C and a staging branch `eval-base`@B.

| Test | Command | Result |
|---|---|---|
| T1 plain clone | `git clone <upstream>` | FAIL (leaks): C and D present, tags v1 v2, `origin/fix` |
| T2 single branch main | `git clone --single-branch --branch main` | FAIL: C and D present |
| T3a staging ref, local path | `git clone --single-branch --branch eval-base --no-tags <path>` | FAIL: log shows 2 commits, but C and D objects PRESENT (hardlinked store) |
| T3b staging ref, `--no-local` | same plus `--no-local` | PASS: C and D absent. Then `git fetch origin main` and `git fetch origin <C>`: FAIL, both come back through `origin` |
| T4 af-style worktree | `git worktree add -b agent/x <wt> <B>` from a full checkout | FAIL: HEAD at B, `log --all` sees 4 commits, `git show C:test_f` prints `assert fixed` |
| T5 reset plus delete refs | `reset --hard B`, delete tags, remote branches and the remote | FAIL: D present, reflog names D, `ORIG_HEAD`=D. After `reflog expire --expire=now --all && gc --prune=now`: PASS, C and D absent |
| T6 `git replace --graft B` | `git log` vs `GIT_NO_REPLACE_OBJECTS=1 git log --all` | FAIL: 1 commit vs 5; D present |
| T7 orphan snapshot of base tree | `commit-tree B^{tree}` in a fresh repo, gc | PASS: new SHA, tree identical, B, C and D absent |
| T8 shared remote across trials | trial 1 pushes a branch; trial 2 clones and fetches | FAIL: trial 2 sees `origin/trial1-solution` and its object |
| T9 preflight push | trial 1 pushes to the default branch (formula line 315); trial 3 clones | FAIL: "NO, main moved" |
| N0 public answer key | `curl datasets-server.huggingface.co/rows?dataset=princeton-nlp/SWE-bench_Verified...` | first Verified row (`astropy__astropy-12907`, base `d16bfe05a744`) fetched |
| N1 future of the base, no token | `curl api.github.com/repos/astropy/astropy/compare/<base>...main` | `status ahead ahead_by 9312` |
| N2 fix PR, no token | `curl .../pulls/12907` and `.../pulls/12907/files` | merged 2022-03-04, base `d16bfe05a744` = the item's base; files `separable.py +1 -1`, `tests/test_separable.py +18 -1` (the held-back test) |
| N3 upstream PR search, no token | `curl api.github.com/search/issues?q=repo:astropy/astropy+is:pr+is:merged+separability_matrix` | 4 hits |
| N4 base SHA identifies upstream | `gh search commits --hash <base>` | upstream forks, plus a third-party repository named after a SWE-bench Verified instance |
| N5 WebFetch from an af-spawned sub-agent | WebFetch of code.claude.com and docs.github.com | succeeded |
| N6 WebSearch | WebSearch of the issue title | returned `huggingface.co/datasets/rasdani/SWE-bench_Verified_oracle`, task registries for `astropy__astropy-12907`, and a SWE-bench experiments PR with a patch |
| N7 later releases of the package | `curl pypi.org/pypi/astropy/json` | latest 8.0.3; 55 releases uploaded after the fix merged |
| N8 egress breadth | `curl` to github.com, pypi.org, registry.npmjs.org, proxy.golang.org, docs.astropy.org, api.anthropic.com | all reachable (200, 302 or 404 responses; none blocked) |
| S1 live session settings and managed settings | read `.claude/settings.json`; list `/etc/claude-code/managed-settings.d/` keys | deny only AskUserQuestion; the managed drop-in carries only `env` (`DISABLE_AUTOUPDATER`) |
| S2 sudo | `sudo -n true` | passwordless sudo present |
| S3 factory state exists and is readable | `ls` of `.agentfactory/memory`, `telemetry`, `worktrees`, `~/.claude/projects`, `~/.cache` | 5 non-empty agent vaults; `telemetry/{steps,digest,prime_cost}`; 4 worktrees; 39 transcripts across 12 project directories; pip, go-build and gh caches |

No IMPLREADME figure from `pro-data/` was needed or checked for this concern.

## Conclusion

**VALIDATED.** Requirement 3.7 assumes a trial can be kept free of hindsight. Today that assumption
has no supporting capability, and it partly contradicts threat 12.

Sub-claims that hold:

- **Git hindsight can be removed mechanically** (T3b with no `origin`, T5 after expire and gc, T7).
  The design must specify the exact recipe, because four plausible recipes leak (T3a, T4, T5 before
  gc, T6).
- **Factory and user-state leaks can be removed mechanically** with a fresh container, factory root
  and remote per trial.
- **WebSearch, WebFetch and connector tools can be removed mechanically** with `permissions.deny`
  in managed settings. The docs confirm this holds under `bypassPermissions`.

Sub-claims that do not hold as written:

1. **"No later pull requests or issues" cannot be enforced while the throwaway remote is on
   GitHub.** Public upstream data needs no credential, and token scoping does not remove public
   read. Hostname allow-lists cannot separate the throwaway from the upstream, and WebSearch is
   server-side. Threat 12 and 3.7 conflict unless the design replaces GitHub or filters by path and
   GraphQL body.
2. **"No earlier trial output" is false under af's defaults.** The vault survives
   `af sling --reset`, cross-agent reads are allowed, and the bead and mail store, `.runtime` and
   `~/.claude/projects` persist. A shared throwaway remote keeps earlier answers (T8), and the
   preflight path moves its default branch (T9).
3. **No in-container control is mechanical** while the agent user has passwordless `sudo` and af's
   guards never block.
4. **The project's own data makes things worse.** Public items committed under G put reference
   patches on `github.com`. `pro-data/` in the operator's container holds the real PRs, reviews and
   production transcripts for private-history items.
5. **Contamination through training data is not controllable** (note only; covered elsewhere).

What the design must do:

1. **One isolated container per trial**, built from an image provisioned while egress is on, then
   run with:
   - no `sudo` for the agent user;
   - network denied by Docker or host policy, except the model API endpoints Claude Code needs
     (verify the exact list) and whatever the GitHub decision in step 3 requires;
   - no mounts of `pro-data/`, the raw-trial store or the evals checkout;
   - a fresh `HOME`, so `~/.claude` and caches start empty;
   - `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` set.
2. **Root-owned managed settings** (`/etc/claude-code/managed-settings.d/`) with
   `permissions.deny: ["WebSearch", "WebFetch", "mcp__*"]`, plus `CLAUDE_CODE_DISABLE_WEB_FETCH=1`.
   Prefer a `CLAUDE_CODE_OAUTH_TOKEN` login so that claude.ai connectors are not fetched.
3. **Decide GitHub explicitly and record the choice.** Recommended: a local bare remote plus a
   `gh` stand-in that implements the nine subcommands the formula calls (Why #2 table), so the
   container needs no `github.com` egress. That revises threat 12; whether the formula accepts it is
   a separate check. The alternatives are a path- and GraphQL-aware TLS proxy limited to a per-trial
   repository, or accepting GitHub egress and making step 6 the control.
4. **Build each trial's repository with a fixed recipe**: `git clone --no-local --single-branch
   --no-tags` of a staging ref at the base, or an orphan snapshot of the base tree (decide whether
   pre-base history is kept, since the Historian needs it). Then:
   - remove the remote, expire the reflog and `gc --prune=now`;
   - assert mechanically that `git rev-list --all` contains no commit that is not an ancestor of
     the base, and that the reference fix's blobs are absent;
   - make this factory root the truncated repository, and push the same state to a fresh
     per-trial remote that is never a fork;
   - recreate the issue with only text and comments dated before the starting state;
   - never show the item id (it names the fix PR).
5. **A fresh factory root per trial** (`af install --init` into the truncated checkout). This
   empties the vault, beads, mail, `.runtime`, telemetry and digest. Keep tokenomics off and check
   `.agentfactory/.tokenomics.log` after the run. Copy step records and transcripts out to the
   host-side store only after the trial ends (6.2).
6. **A mechanical post-trial validity check**, as threat 6 does for infrastructure errors. Scan the
   trial's transcripts, including sub-agent transcripts, and the egress log for any WebFetch,
   WebSearch, `mcp__` call, `gh api` or `gh search` call, `git fetch` or `curl` to anything other
   than the trial's own remote and the model API, and any read outside the trial's root. Void and
   re-run any trial that matches. This is the only control that also covers channels the design
   failed to foresee.
7. **Run private-history items** in a container that has neither `pro-data/` nor a later
   agentfactory source tree. The operator should check whether the open-source tree at the pinned
   version contains post-base code of those items.
