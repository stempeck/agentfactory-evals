# Concern #7 Investigation: Session transcripts can be copied out before Claude Code deletes them

**Investigated by**: Sub-agent
**Date**: 2026-11-29

## Verdict: VALIDATED

## Summary

The requirement can be built, but nothing that exists today meets it, and the assumptions behind
it are incomplete. IMPLREADME's Facts bullet ("Claude Code deletes session transcripts after 30
days, and starting it in a container can trigger that deletion") is correct but under-specified.

What holds:
- 30 days is the *default* of `cleanupPeriodDays`. The value can be changed: minimum 1, and `0`
  has been rejected since 2.1.89 (before that, `0` silently turned transcript writing off).
- Deletion runs as a background sweep after **any** Claude Code session starts, not only in a
  container.
- Age is the file's **mtime** measured against the container's clock. A session directory is
  judged by the newest mtime of any file inside it (confirmed in the code inside the pinned
  binary, 2.1.322).
- A fresh container has no `~/.claude/.last-cleanup` sentinel, so its first `claude` launch
  sweeps without the usual 10-minute delay. Transcripts copied in with their old mtimes kept
  (tar, `cp -a`, `docker cp`) are deleted on the spot.

What is missing:
- Today nothing sets retention, copies transcripts out, or keeps them past the container:
  - the open-source container script mounts nothing over `~/.claude`;
  - af sets no retention key and never copies transcripts;
  - no settings scope on this machine sets `cleanupPeriodDays`.

What is unsafe as worded:
- Copying "at `instance_end`" is too early: the session keeps writing after `af done`.
- Restoring stored transcripts into a live `~/.claude/projects` (for 6.3 or for fixtures) gets
  them swept.

Deletion paths IMPLREADME does not name:
- re-creating the container;
- a lower `cleanupPeriodDays` in a project or local settings file;
- variables or flags that stop transcripts from being written at all.

Mapping a trial to its files is possible with what af records today:
- `instance_id` gives the trial's `session_id`s, from `session_start` and `step_*` records;
  `instance_start` carries none;
- `worktree_id` gives the project directory;
- the directory also holds the grader sessions;
- the design must handle the rare reuse of a 24-bit worktree id.

## 5-Whys Analysis

### Why #1: Why could a trial's transcripts be lost before `/perfeval-agent` reads them?

Claude Code deletes them by itself. The documented key is `cleanupPeriodDays`:

> "Set how many days Claude Code keeps session transcripts and other application data before
> deleting them. Claude Code runs the deletion as a background sweep after a session starts …
> **Type**: number of days, a whole number, minimum `1` · **Default**: `30`"
> (https://code.claude.com/docs/en/settings-reference.md, `### cleanupPeriodDays`, read 2026-11-29)

The paths it deletes include `projects/<project>/<session>.jsonl`, `projects/<project>/<session>/subagents/`
("removed with the parent session transcript when it ages out") and `projects/<project>/<session>/tool-results/`
(https://code.claude.com/docs/en/claude-directory.md, "Cleaned up automatically", read 2026-11-29).
The installed and pinned binary carries the same default: `var OLt=30` and
`cleanupPeriodDays:()=>E().int().positive()` in `~/.local/share/claude/versions/2.1.322`.
The open-source agentfactory pins this version at `quickstart.sh:105`
(`CLAUDE_CODE_VERSION="2.1.322"`).

Its own skill already warns about the hazard:
`internal/cmd/install_skills/perfeval-agent/SKILL.md:20-21`: "never run `claude` inside the
factory environment: a launch there can purge the old session transcripts this skill measures."

### Why #2: Why does "starting it in a container" trigger the deletion?

Three facts combine.

1. **Every session start is a sweep opportunity.** af launches every agent as an interactive
   `claude --dangerously-skip-permissions` (`internal/session/session.go:757`). The fidelity and
   quality gates run `claude -p --model haiku …` without `--bare` (`hooks/fidelity-gate.sh:287`,
   `hooks/quality-gate.sh:142`). Only `--bare` skips the sweep (claude-directory.md, "Claude Code
   skips the age-based sweep in these cases: Bare mode …").
2. **The throttle lives in `~/.claude`.** "If Claude Code ran the sweep in any session on the same
   machine in the last 24 hours, it delays this session's sweep by at least 10 minutes"
   (https://code.claude.com/docs/en/monitoring-usage.md, "Retention sweep event"). The binary
   implements this with a `.last-cleanup` sentinel. The string table includes
   `".npm-cache-cleanup",".version-cleanup",".last-cleanup"`, and on this machine the file is
   `~/.claude/.last-cleanup`. A newly created container has no sentinel, so its first launch
   sweeps at once, in the background.
3. **Age is the file's mtime, not when the eval wrote it.** From the 2.1.322 bundle:
   - the cutoff is `function Pe(e){let r=new Date(Date.now()-e*24*60*60*1000)…}`;
   - a file is deleted when `if(!(m.mtime<r))return n.filesRetainedFresh++,!1; … await s.unlink(e)`;
   - a session directory is judged by the newest `mtimeMs` of any file in its tree.

   So a transcript restored with its original mtime (tar extraction, `cp -a`, `rsync -a` and
   `docker cp` all keep it) is "older than 30 days" the moment it lands. The next launch deletes it.

A fourth path is a **hypothesis, not established**. Suppose a container shares a host `~/.claude`
by bind mount. It sweeps with *the container's* merged settings, and host managed settings
(`/Library/Application Support/ClaudeCode/` on macOS) do not exist inside a Linux container.
So it applies the 30-day default even when the host was configured to keep files longer.
IMPLREADME does not say which mechanism hit the production factory.

### Why #3: Why does nothing today stop this for the evals?

- **No retention is set anywhere.** Every settings scope on this machine was checked: user
  `~/.claude/settings.json` (keys: `skipDangerousModePermissionPrompt`, `theme`), the agent's
  generated project `.claude/settings.json` (keys: `env`, `hooks`, `permissions`, `statusLine`;
  `env` holds only `DISABLE_AUTOUPDATER`), no `settings.local.json`, and no
  `/etc/claude-code/managed-settings.json`. None sets `cleanupPeriodDays`, so the effective
  value is 30.
- **af never sets it either.** A grep of the open-source tree at 54e6f11 for `cleanupPeriodDays`
  returns nothing, and for `SKIP_PROMPT_HISTORY|no-session-persistence|persistSession` it finds no
  setter.
- **The open-source container keeps `~/.claude` in its writable layer.** `quickdocker.sh` mounts
  only the iOS workspace (`:562`), the memory vault (`:582`) and Codex auth read-only (`:596`).
  Re-creating the container deletes every transcript, whatever the retention. IMPLREADME seed
  note 8 already says this of the container copy of `pro-data/` ("so does re-creating the
  container").
- **The evals repository has no code** (`origin/main` tracks only README, LICENSE, .gitignore
  and the config JSON).

### Why #4: Why is "copy at `instance_end`" (the brief's suggestion) not enough by itself?

`instance_end` is written inside `af done` (`internal/cmd/done.go:705-708`). After it, the same
session still:
- sends WORK_DONE;
- may run a boundary handoff (`done.go:855-895`), which respawns the pane and starts a *new*
  session id in the same project directory;
- finishes its turn, which fires the Stop-hook fidelity gate. That gate is a separate
  `claude -p` session whose transcript lands in the same project directory; perfeval treats
  "grader sessions are those whose first prompt starts 'Current step:'" (`SKILL.md:274-276`);
- calls `finishDispatchedSession`, which removes the worktree (`done.go:909-940`).

Removing the worktree deletes `.runtime/session_id` and `.runtime/transcript_path`, the two
files af uses to find the transcript (`internal/cmd/telemetry_record.go:100-101`,
`internal/cmd/telemetry_generation.go:390-391`). It does **not** touch
`~/.claude/projects`: no af code removes anything under the Claude config directory.

So the copy taken at `instance_end` misses the tail. Session ids must come from the telemetry
steps log at the factory root (`.agentfactory/telemetry/steps/<agent>.jsonl`), not from
`.runtime/`.

### Why #5: Why must the design itself solve the trial-to-files mapping and the restore path?

- **Mapping.** `StepEvent` carries `session_id`, `worktree_id` and `instance_id`
  (`internal/telemetry/event.go:141-162`). On this machine's steps log, `session_start`,
  `step_start` and `step_end` records carry a non-empty `session_id`; `instance_start` records
  do not.

  The project directory is the agent's working directory with `/`, `.` and `_` replaced by `-`
  (`telemetry_generation.go:344-359`, measured by af on 548 of 548 directories). The docs state
  the broader rule "every character other than letters and digits replaced by `-`"
  (claude-directory.md, scratchpad section). Both give the same result for af paths (checked on
  this worktree).

  Sub-agent transcripts are at `<session>/subagents/agent-<id>.jsonl` plus `.meta.json`
  (layout seen locally with ids masked; `perfeval.py:251-252`).

  Worktree ids are `"wt-" + 6 hex` from 3 random bytes, with no check against history
  (`internal/worktree/worktree.go:398-405`). A later trial can therefore land in an existing
  project directory. The mapping must use session ids or a directory snapshot, not the
  directory name alone.
- **Restore.** perfeval reads transcripts from any number of roots and merges copies
  (`perfeval.py:184-212`, `--transcripts` "repeatable", `SKILL.md:44-45`). So 6.3 does not need
  transcripts back under a live `~/.claude/projects`. Restoring them there would get them swept
  at the next launch, because of the mtime rule (Why #2).

  6.1 stores raw material compressed. perfeval globs plain `*.jsonl`, so a stored cycle must be
  unpacked into a scratch root and passed with `--transcripts`.

**Root cause:** IMPLREADME states the deletion as a fact ("after 30 days", "starting it in a
container") without its mechanism:
- the sweep runs at every session start;
- the cutoff compares file mtime with the container clock;
- the throttle sentinel and the setting both live in `~/.claude`, which the container
  discards.

Nothing in the open-source agentfactory or its container script sets retention, copies
transcripts out, or survives re-creating the container. 6.2's "copied out before anything can
delete them" is therefore a new capability the evals project must build. The obvious trigger
(`instance_end`) is too early, and the obvious restore (copy back into `~/.claude/projects`)
destroys the data.

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| Default 30 days, minimum 1, any scope | settings-reference.md `### cleanupPeriodDays` (fetched 2026-11-29) | "Type: number of days, a whole number, minimum `1`" · "Default: `30`" · "Scope: Any file" |
| `0` rejected, large value advised | same; binary 2.1.322 validation tip | "Setting `0` fails validation, so pick a large value such as `3650`"; "(0 is rejected because it previously silently disabled all transcript writes …)" |
| `0` used to disable writing | Claude Code CHANGELOG 2.1.89 (raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md) | "Changed `cleanupPeriodDays: 0` … to be rejected with a validation error — it previously silently disabled transcript persistence" |
| Earlier bug deleted data past 30 days despite the setting | CHANGELOG 2.1.101 | "Fixed `--setting-sources` without `user` causing background cleanup to ignore `cleanupPeriodDays` and delete conversation history older than 30 days" |
| Sub-agent directory removed with its parent | CHANGELOG 2.1.110; claude-directory.md | "Fixed session cleanup not removing the full session directory including subagent transcripts"; "`<session>/subagents/` … removed with the parent session transcript" |
| Very large values once misbehaved (fixed before the pin) | CHANGELOG 2.1.310 | "Fixed background cleanup deleting some recent files … when `cleanupPeriodDays` is set to a very large value" |
| Sweep runs after any session start, once per session, throttled 24 h | monitoring-usage.md "Retention sweep event" | "runs the sweep in the background at most once per session … If Claude Code ran the sweep in any session on the same machine in the last 24 hours, it delays this session's sweep by at least 10 minutes" |
| Only `--bare` skips it | claude-directory.md | "Bare mode: when you run `claude -p` with `--bare`, Claude Code doesn't run the sweep" |
| Age is mtime against `Date.now()` | binary 2.1.322 (read-only string search) | `new Date(Date.now()-e*24*60*60*1000)`; `if(!(m.mtime<r))return n.filesRetainedFresh++,!1;… await s.unlink(e)` |
| Throttle sentinel in the config dir | binary 2.1.322; local `ls` | `".last-cleanup"` in the sentinel list; present at `~/.claude/.last-cleanup` |
| Settings precedence; managed path | settings.md; managed-settings.md | "managed settings, command line, project local, shared project, user"; Linux `/etc/claude-code/managed-settings.json`, macOS `/Library/Application Support/ClaudeCode/managed-settings.json` |
| Managed value wins even over broken lower files | claude-directory.md | "When managed settings provide `cleanupPeriodDays`, Claude Code runs the sweep at the managed value even when a lower-priority settings file has errors" |
| A managed file that cannot be parsed stops Claude Code | managed-settings.md:324 | "present but can't be parsed as a JSON object, Claude Code refuses to start" |
| Ways transcripts are never written | claude-directory.md "Plaintext storage" | `CLAUDE_CODE_SKIP_PROMPT_HISTORY` "to skip writing transcripts"; `--no-session-persistence` with `-p` |
| `CLAUDE_CONFIG_DIR` moves the tree | settings.md note; `telemetry_generation.go:406-415`; `perfeval.py:184-187` | "Claude Code then stores your settings, session history, and plugins there"; af and perfeval both honour it |
| A profile cannot set `CLAUDE_CONFIG_DIR` | `USING_MODELS.md:78-84` | "A profile cannot name `CLAUDE_CODE_PLUGIN_DIRS` or `CLAUDE_CONFIG_DIR`" |
| af launch line has no `--bare` or `--setting-sources` | `internal/session/session.go:757` | `claude := "claude --dangerously-skip-permissions"` |
| Gate graders are full `claude -p` sessions | `hooks/fidelity-gate.sh:287-288` | `claude -p --model haiku --max-turns 1 --settings '{"disableAllHooks": true}'` |
| Perfeval warns that launches purge transcripts | `internal/cmd/install_skills/perfeval-agent/SKILL.md:20-21` | "a launch there can purge the old session transcripts this skill measures" |
| Perfeval reads backup roots | `SKILL.md:44-45`; `perfeval.py:201-212` | "add --transcripts <dir> for each transcript backup root"; `merged_files` "the larger wins" |
| Perfeval's layout rule | `SKILL.md:274-276` | "`~/.claude/projects/<dir>/<session>.jsonl`, `<dir>` ending `<worktree>--agentfactory-agents-<agent>`; sub-agents under `<session>/subagents/`" |
| af's directory-name rule | `internal/cmd/telemetry_generation.go:344-359,376-384` | `strings.NewReplacer("/", "-", ".", "-", "_", "-")`; `<configDir>/projects/<slug>/<sessionID>.jsonl` |
| Step records carry ids | `internal/telemetry/event.go:141-162`; local steps log (fields only) | `WorktreeID`, `InstanceID`, `SessionID`; `instance_start` has an empty `session_id`, the other events do not |
| `instance_end` is not the end of writing | `internal/cmd/done.go:705-708, 855-895, 909-940` | `ev.Event = telemetry.EventInstanceEnd` … `runBoundaryHandoff(…)` … `finishDispatchedSession` → `worktree.RemoveAgent` → `selfTerminate` |
| `.runtime` pointers disappear with the worktree | `telemetry_record.go:100-101`; `telemetry_generation.go:390-391` | read from `<workDir>/.runtime/session_id` and `.runtime/transcript_path` |
| Worktree id is 24 random bits | `internal/worktree/worktree.go:398-405` | `b := make([]byte, 3)` … `return "wt-" + hex.EncodeToString(b)` |
| Container keeps `~/.claude` in its writable layer | `quickdocker.sh:562,582,596` | only iOS, memory-vault and `.codex:ro` mounts |
| Pinned Claude Code version | `quickstart.sh:105`; `claude --version` | `CLAUDE_CODE_VERSION="2.1.322"`; installed `2.1.322 (Claude Code)` |
| `fable-implement` dispatches no child agents | dev factory `store/formulas/fable-implement.formula.toml` | grep for `sling`/`dispatch` finds only "`af done` mails WORK_DONE to the dispatcher" |

## Tests Performed

| Test | Command | Result |
|---|---|---|
| Retention set in any scope on this machine | `jq '.cleanupPeriodDays'` over user, project, local and managed settings files | PASS (finding): none sets it → effective 30 days (default) |
| Claude Code version | `claude --version` | 2.1.322, the same as the OSS pin `quickstart.sh:105` |
| `CLAUDE_CONFIG_DIR` in this environment | `echo ${CLAUDE_CONFIG_DIR:-<unset>}` | unset → `~/.claude` |
| Docs: key definition, cleanup paths, sweep timing, precedence, managed path | `curl` of the five `code.claude.com/docs/en/*.md` pages into a scratch dir; `grep`/`sed` | quoted above; 0 rejected, minimum 1, default 30, at most once per session, 24 h throttle, `--bare` exempt |
| Changelog history of the key | `curl` CHANGELOG.md; `grep -n cleanupPeriodDays`; versions mapped to `## ` headers | 2.1.89 (`0` rejected), 2.1.101, 2.1.110, 2.1.248, 2.1.310, 2.1.317 changes affect retention |
| How age is measured | read-only `grep -a -b -o` and `dd` around `filesRetainedFresh` in the 2.1.322 binary | PASS: mtime against `Date.now()`; session dir = newest mtime in its tree; `.last-cleanup` sentinel |
| Default constant in the binary | `grep -a -o 'var OLt=[0-9]+'` | `var OLt=30` |
| Throttle sentinel location | `ls`/`date -r` on candidate paths | `~/.claude/.last-cleanup` exists (inside the config dir) |
| Directory-name rule matches both formulas | `sed 's#[/._]#-#g'` vs `sed 's#[^A-Za-z0-9]#-#g'` on this worktree's agent dir; `-d` check | PASS: identical, and the directory exists |
| Transcript layout | `find` in this worktree's project dir with ids masked by `sed` | `<session>.jsonl`, `<session>/subagents/agent-<id>.jsonl` + `.meta.json`, `<session>/tool-results/` |
| Step records carry session ids | `jq` field presence (booleans only) on `.agentfactory/telemetry/steps/rootcause-all.jsonl` | `session_start`, `step_start`, `step_end`: present; `instance_start`: empty |
| af ever deletes Claude data | `grep -rn 'RemoveAll\|os.Remove('` filtered for claude/projects/transcript | PASS: no af code removes anything under the Claude config dir |
| OSS sets retention or disables persistence | `grep -rn -i 'cleanupPeriod\|SKIP_PROMPT_HISTORY\|no-session-persistence\|persistSession'` | nothing sets them |
| Live sweep in a scratch `CLAUDE_CONFIG_DIR` | not run | NOT RUN: it starts a Claude Code session, uses the subscription, and the sweep also cleans the shared temp directory (images, other sessions' scratchpads) unless `CLAUDE_CODE_TMPDIR` is isolated. That breaks the no-state-change rule; the design's instrument check should run it inside the eval container |
| IMPLREADME figure "deletes … 30 days" (Facts; seed note 10) | docs + binary default | reproduced as the *default* (configurable); `pro-data/` was not opened, so whether the production factory used the default is "not reproduced (operator should recheck locally)" |

## Conclusion

**VALIDATED.** The risk is real: the requirement holds only if the design builds a capability
that does not exist today and avoids two traps the wording invites.

Sub-claims that hold:
- Claude Code deletes transcripts on a 30-day default (docs; `var OLt=30`).
- Any session start, including the first in a fresh container, can run the deletion (docs;
  `.last-cleanup` sentinel; `session.go:757`; `fidelity-gate.sh:287`).
- Seed note 10's "30 days after each run" matches the default, measured from the last write to
  the session's files.
- Retention can be raised: managed scope wins over every other scope, and the minimum is 1.
- af's records are enough to map a trial to its transcript files: `session_id`, `worktree_id`
  and `instance_id` in the factory-root steps log.
- `/perfeval-agent` can read copied transcripts from a separate root without restoring them
  (`--transcripts`, repeatable).

Sub-claims that do not hold, or are missing:
- Nothing today sets retention, copies transcripts out, or survives re-creating the container
  (`quickdocker.sh` has no `~/.claude` mount).
- Age is mtime, so restored or copied-in transcripts die at once. This contradicts any plan to
  rebuild a stored cycle under `~/.claude/projects` for 6.3 or for fixtures.
- `instance_end` comes before the last transcript writes: the final turn, grader sessions and a
  possible boundary-handoff session. The worktree removal that follows deletes `.runtime/`
  session pointers.
- Further deletion and non-writing paths are not named in IMPLREADME:
  - re-creating the container;
  - a lower value in a project or local settings file;
  - `CLAUDE_CODE_SKIP_PROMPT_HISTORY` or `--no-session-persistence`;
  - the old `0` semantics on versions before 2.1.89.
- 24-bit worktree ids can recur, so a project directory alone does not identify a trial.

What the design must do:
1. **Pin retention at managed scope in the image.** Write `/etc/claude-code/managed-settings.json`
   containing `{"cleanupPeriodDays": 3650}`. Use the documented example value, not an extreme
   one (see the 2.1.310 fix). Validate the file as JSON at build time, because a malformed
   managed file stops Claude Code from starting. Managed scope beats a lower value in any
   project or local file.
2. **Run a preflight check before every cycle that refuses to start when:**
   - the managed value is missing or different;
   - `CLAUDE_CODE_SKIP_PROMPT_HISTORY` is set in the container's environment or in any generated
     settings `env` block;
   - the installed Claude Code version differs from the recorded pin.

   Record the version per trial (5.5 already asks for it), because retention semantics changed
   across versions.
3. **Copy out per trial, after the agent's session has exited** (tmux session gone,
   `finishDispatchedSession` done), not at `instance_end` alone. Copy the trial's whole project
   directory `<CLAUDE_CONFIG_DIR>/projects/<slug of the agent working dir>/`: every
   `<session>.jsonl`, `<session>/subagents/*.jsonl` and `.meta.json`, `<session>/tool-results/`,
   and the grader sessions in it.
   - **Native layout:** keep relative paths, so the copy is a valid `--transcripts` root (seed
     note 1).
   - **Compression:** compress it per trial (6.1).
   - **Target:** a host bind-mounted, git-ignored directory, so it survives re-creating the
     container (6.5, seed note 8).
   - **Second pass:** a second copy at cycle stop is a cheap safety net; on overlap, keep the
     larger copy, as perfeval does.
4. **Map trial to files from records, not from directories.** For each trial, store:
   - `instance_id`, `agent` and `worktree_id`;
   - the set of `session_id`s from `session_start`/`step_*` records with that `instance_id` in
     `.agentfactory/telemetry/steps/<agent>.jsonl` (telemetry must be on: threat 15);
   - the computed slug.

   Check that every recorded session has its `<session>.jsonl` in the copy. If one is missing,
   mark the trial invalid (infrastructure), never failed. If the project directory already
   existed before the trial (a reused worktree id), copy only that trial's session ids and the
   grader sessions inside its time window.
5. **Never put stored or seed transcripts back under a live `projects/` tree.** Unpack a stored
   cycle into a scratch directory outside any `CLAUDE_CONFIG_DIR` and pass it with
   `--transcripts` (6.3). Do not bind-mount the operator's host `~/.claude` into the container.
6. **Never launch `claude` in the eval container outside a trial** (perfeval `SKILL.md:20-21`).
   Make the retention instrument check a scripted test in the container:
   - use a throwaway `CLAUDE_CONFIG_DIR` plus `CLAUDE_CODE_TMPDIR`;
   - plant one file with a 60-day-old mtime and one fresh file;
   - start one session and expect the old file to stay under the pinned managed value.

   That test replaces the live run this investigation could not do.
