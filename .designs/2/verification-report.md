# Fidelity Verification Report

## Summary
- Total claims checked: 237
- Verified: 196
- Inaccurate: 9 (with corrections; INACCURATE table rows: 9)
- Unverifiable: 5 (excluded)
- Unverifiable-external (documentation outside the repo): 27 (listed below)
- Merged from the two verifier reports below; each keeps its own claim table, external-documentation claims and cross-analysis contradictions.

## Elevation and six-sigma analyses (verification-elevation-gaps.md)

Scope: `elevation_assessment.md` and `six_sigma_gaps.md`. Checked 2026-11-29 against the real files.
Path shorthand: `$A` = `/home/dev/projects/agentfactory` · `$S` =
`/home/dev/af/agentfactory-evals/.agentfactory/store/formulas` · `$SK` =
`/home/dev/af/agentfactory-evals/.claude/skills/perfeval-agent` · `$ROOT` = this worktree.
`E` = elevation_assessment.md, `S6` = six_sigma_gaps.md. Every "read" below is `sed -n` or `grep -n`
on the absolute path. The store copy and the source copy of `fable-implement.formula.toml` are
byte-identical (`cmp`), so formula line numbers hold for both. Inside table cells the regex
alternation bar is written OR and a shell or jq pipe is written "piped to", so that every row
parses into its columns.

### Summary
- Total claims checked: 136
- Verified: 113
- Inaccurate: 6 (with corrections)
- Unverifiable: 3 (excluded)
- Unverifiable-external (documentation outside the repo): 14 (listed below)

INACCURATE rows: 13, 14, 23, 45, 55 (elevation_assessment.md) and 73 (six_sigma_gaps.md).
None of the six overturns a verdict or a gap; rows 55 and 73 change what the design may rely on.
Rows classed VERIFIED that carry a note in the Correction column: 3, 17, 35, 43, 70, 72, 98.

### Claim Details

| # | Claim | Source File | Classification | Correction (if inaccurate) | How verified |
|---|---|---|---|---|---|
| 1 | "One Factory Per Repo" at `$A/USING_AGENTFACTORY.md:805-807` | E | VERIFIED | | read L803-808: heading at L805, text at L807 |
| 2 | State path constructors at `$A/internal/config/paths.go:13-39`, `:72`, `:82` | E | VERIFIED | | read L1-90: constructors L13-39, `MemoryDir` L72, `AgentMemoryDir` L82 |
| 3 | `$A/quickdocker.sh:600-608` creates a factory container with no bind mount by default; vault, telemetry and transcripts are container-local | E | VERIFIED | Note: `docker run` spans L600-609 and also sets `--tmpfs /tmp` | read L536-630; `grep -nE '(^ OR [^a-zA-Z])-v  OR --mount OR --volume'` shows only three conditional `-v` args (L562, L582, L596) |
| 4 | Vault placed outside worktrees and agent directories for durability, `paths.go:64-72` | E | VERIFIED | | read L64-72 (comment names both directories and gives durability as the reason) |
| 5 | `$A/internal/cmd/reset.go:34-36`: `--reset` reports the vault "NOT touched" | E | VERIFIED | | read L31-37; the phrase is at L36 |
| 6 | af has no verb that empties the vault; verbs are add, list, show, graduate, expire, pin, unpin, import, export, status, check (`memory.go:103-208`) | E | VERIFIED | | `grep -nE 'Use: +"' memory.go` gives exactly those 11 at L103-208; `grep -nE 'Use: +"(delete OR clear OR purge OR rm OR remove OR wipe OR reset)'` returns nothing; `af memory --help` lists the same 11 |
| 7 | Learned-data cache at `$A/internal/telemetry/rebuild.go:10-16`; rebuilt at every step close and by `af telemetry rebuild` (`:27-28`, `:84`) | E | VERIFIED | | read L1-90: comment and const L10-16, two writers named L27-28, `RebuildLearnedDigests` L84; `done.go:239-242` refreshes the cache after each `step_end` |
| 8 | `git worktree add` at `$A/internal/worktree/worktree.go:505`; removal deletes only the worktree's own branch (`:749`, `:779`) | E | VERIFIED | | `grep -n` gives L505, L749, L779 (`git branch -D meta.Branch`) |
| 9 | `load-context` accepts four input forms; the third and fourth are a problem file path and inline requirements (`$S/fable-implement.formula.toml:149-150`), both MODE=issue | E | VERIFIED | | read L110-150: pull request L113, issue link L146, problem file L149, inline L150 |
| 10 | The pull-request leg stays: `gh pr create` at L1292 | E | VERIFIED | | read L1279-1322 |
| 11 | Profile names live in the tracked `.agentfactory/models.json` | E | VERIFIED | | `git ls-files .agentfactory` (6 files); `jq` on `models.json` |
| 12 | `instance_start` records formula digest, af version and commit, tokenomics state, checkout commit, input digest at `$A/internal/cmd/sling.go:835-862` | E | VERIFIED | | read L828-866 (fields set at L849-862) |
| 13 | "Correction to the snapshot. Its superseding fact 8 says no plain-text mode was found." | E | INACCURATE | Stale. The current snapshot fact 8 says the formula accepts four forms, two of them plain text (L149, L150), and notes its own correction dated 2026-11-29. The snapshot and the formula now agree; no correction to the snapshot is outstanding | read `codebase-snapshot.md` L53-58 |
| 14 | "MODE has two values, but MODE=issue covers four input forms" | E | INACCURATE | MODE has two values (`pr`, `issue`). MODE=issue covers THREE of the four forms (issue link, problem file path, inline requirements); the pull-request link form is MODE=pr (L113-115). The same file's Phase 0 row 5 states it correctly | read formula L110-150 |
| 15 | `compareChecks` at `$A/internal/cmd/telemetry_compare.go:365-385` runs 16 checks: distinct ids, arm size, formula, completion, steps closed, coverage, af commit, model, host version, checkout commit, input digest, attestation, base commit, digest, posture, nesting | E | VERIFIED | | read L360-385: function L365-384, 16 entries in that order |
| 16 | A failed check voids the verdict at `telemetry_compare.go:738-747` | E | VERIFIED | | read L730-750 |
| 17 | The verb voids on a model difference (`:374`) and on a short arm (`:432`) | E | VERIFIED | Note: the arm-size comparison is at L438 (function from about L430); arm size is 5 (`$A/internal/tokenomics/protocol.go:25`) | `grep -n 'compareCheckModel OR ProtocolArmSize'` |
| 18 | `instance_end` written at `$A/internal/cmd/done.go:706-720`; the formula is hashed again there | E | VERIFIED | | read L695-725: event L708, re-hash L719-721 |
| 19 | Host version field at `$A/internal/telemetry/event.go:293`, set from the harness version at `$A/internal/cmd/startup_cost.go:231` | E | VERIFIED | | read both lines |
| 20 | `--input-digest` flag at `sling.go:115`; a malformed digest is rejected at `:205-216` | E | VERIFIED | | `grep -n` L115; `validateInputDigest` L212-221, comment from L205 |
| 21 | `sling.go:700-706` refuses when a prior formula is still active | E | VERIFIED | | read L690-712 |
| 22 | Worktree cap at `worktree.go:475-481`; default 4 at `$A/internal/config/config.go:130`; 8 in the tracked `factory.json` | E | VERIFIED | | `grep -n` L475, L481, config.go L130; snapshot 6c (`max_worktrees: 8`) |
| 23 | `reset.go:16-88` "cleans beads, the worktree, `.runtime`, the checkpoint"; "af's reset owns four locations and deliberately spares a fifth" | E | INACCURATE | Incomplete. The function (L16-88) also removes the agent's integration pin (L42) and three files at the FACTORY root: the recovery breaker state `.runtime/recovery/<agent>.json` (L77), the startup measurement `.runtime/startup_turn/<agent>.json` (L80) and the startup mail latches under `.runtime/startup_signal/` (L83). So reset touches at least seven locations, three of them outside the agent directory | read reset.go L1-95; `grep -n 'func startupTurnDir OR func recoveryStateDir OR func startupSignalDir'` |
| 24 | Reset does not name telemetry, the formula store or transcripts | E | VERIFIED | | `grep -n -iE 'telemetry OR formula OR transcript OR projects' reset.go`: one hit, the words "formula beads" in a message (L27) |
| 25 | SessionStart hook entry for vault injection at `memory.go:1115-1122` | E | VERIFIED | | read L1105-1125 |
| 26 | Tokenomics state derived at `$A/internal/cmd/telemetry_attribution.go:68-78`; effort selection `tokenomics_admission.go:530-531`; boundary relaunch `:719` | E | VERIFIED | | read all three ranges (`tokenomicsState` L68-78; `boundaryEfficiencyRelaunch` L719) |
| 27 | Improvement hook at `$A/internal/cmd/improvement.go:30-36`, `:94`; a fired hook edits the factory's store copy of the formula | E | VERIFIED | | read L26-38 and L88-97 |
| 28 | Fidelity gate file `$A/internal/cmd/fidelity.go:93-94`; grader launch `install_hooks/fidelity-gate.sh:287`; log `:302`; mail `:343` | E | VERIFIED | | read each line |
| 29 | Watchdog flags at `$A/internal/cmd/watchdog.go:118-119`; recovery log path `recovery.go:272` | E | VERIFIED | | read L112-121; `grep -n -A` on `recoveryLogPath` |
| 30 | `DISABLE_AUTOUPDATER` at `$A/quickstart.sh:547`, `:1767` and `$A/internal/cmd/harness_window.go:152` | E | VERIFIED | | read each line |
| 31 | Push to the default branch at formula `:310-316` | E | VERIFIED | | read L296-336 (push at L315) |
| 32 | Formula `:1286-1292` opens the pull request on `origin`; the closing-reference check and the lock (`:1309-1319`) run only when the bead holds an issue link | E | VERIFIED | | read L1279-1322 (`if [ -n "$ISSUE_URL" ]` at L1309) |
| 33 | `$SK/SKILL.md:17-21`: never run `claude` in the factory environment (a launch can purge transcripts); never run `af` outside it | E | VERIFIED | | read L15-48 |
| 34 | `.gitignore:37`, `:40` keep private data untracked | E | VERIFIED | | `grep -n -E '^(pro-data/ OR IMPLREADME.md)' .gitignore` |
| 35 | Fast mode has no site in af: `grep -rnE 'FAST_MODE([^L] OR $) OR fast_mode OR fast mode OR fastMode'` over `$A/internal`, `$A/cmd`, both bootstrap scripts and the `USING_*.md` guides, tests excluded, returns nothing | E | VERIFIED | Note: true only when `testdata/` is excluded along with `_test.go`. Excluding `_test.go` alone, the grep returns three fixture lines under `$A/internal/statusline/testdata/` (`README.md:18`, `payload/effort_2_1_281.json:38`, `payload/full_2_1_212.json:27`). No production Go, shell or guide file matches, so "no site" holds | re-ran the grep with `grep -v _test.go` |
| 36 | `/home/dev/.cache/go-build` and `/home/dev/go/pkg/mod` exist on this machine | E | VERIFIED | | `ls -d` on both |
| 37 | Base image `agentfactory-base` at `quickdocker.sh:44` | E | VERIFIED | | `grep -n 'BASE_IMAGE='` |
| 38 | Reset failure paths at `reset.go:45-57` | E | VERIFIED | | read L39-63 |
| 39 | `--steps-log` takes one path and `--transcripts` repeats (`$SK/SKILL.md:39-45`) | E | VERIFIED | | SKILL.md L39-45; `perfeval.py:1025` (`--steps-log`, single) and `:1027` (`--transcripts`, `action="append"`) |
| 40 | `effort_level` is on `session_start` and `step_end` records | E | VERIFIED | | snapshot 6a key sets; `prime.go:125`, `done.go:236` |
| 41 | The task string given to `af sling --agent` is the inline form of L150 | E | VERIFIED | | `af sling --help` (task "embedded in the bead description"); formula L150 |
| 42 | Live `gh issue view` at intake, formula L147-148 | E | VERIFIED | | read L146-148 |
| 43 | "the only mounts are opt-in, `:562`, `:582`" | E | VERIFIED | Note: a third opt-in mount exists at L596 (`AF_CODEX_HOST_DIR`, read-only `~/.codex`). All three are conditional, so the statement holds; a design that lists the variables never to set needs all three | `grep -nE` for `-v ` in quickdocker.sh |
| 44 | ADR-019 L57-59: af must "not assume the container was built by our `quickdocker.sh`" | E | VERIFIED | | read ADR-019 L47-82; the phrase is at L58 |
| 45 | The documented bootstrap is `quickdocker.sh:645-717`, "ending in `af install --init` at `quickstart.sh:1802-1803`" | E | INACCURATE | Partial. `af install --init` is at L1802-1803, but it is not where the bootstrap ends. In the same function quickstart then provisions the manager and supervisor agents (L1809-1831); `main` (L3598-3651) then configures the shell, converges components, launches the optional web UI in the background, and sets up the telemetry backend by default. `quickdocker.sh` also runs steps after step 8 (vault link, build-host). The conclusion drawn (empty vault, no step records) is not contradicted, but an image taken after bootstrap holds two provisioned agents and an installed telemetry backend | read quickstart.sh L1798-1840 and L3584-3660; quickdocker.sh L640-800 |
| 46 | `af telemetry report` is computed from local records | E | VERIFIED | | `af telemetry --help`: "Timing comes from local records" |
| 47 | No container runtime on this machine | E | VERIFIED | | `command -v docker podman nerdctl colima`: all absent |
| 48 | Bootstrap described as taking "a few minutes" at `quickdocker.sh:714` | E | VERIFIED | | `grep -n 'a few minutes'` |
| 49 | ADR-019 Scope (L70-79) "does not constrain what a brand-new container is created with" | E | VERIFIED | | read L70-79; the sentence ends "at first `docker run`" |
| 50 | ADR-022 (L26-48) makes the vault durable by design | E | VERIFIED | | read ADR-022 L24-50 |
| 51 | ADR-015 (L58-115) makes the store copy the formula a factory runs | E | VERIFIED | | read ADR-015 L56-62 and L100-116 |
| 52 | The tracked `telemetry.json` holds a backend endpoint | E | VERIFIED | | snapshot 6c; file is tracked |
| 53 | One GitHub identity exists, with admin on both real repositories | E | VERIFIED | | snapshot 7c (recorded `gh api` output; not re-queried) |
| 54 | Bootstrap asks for a token "with repo and read:org scopes" (`quickdocker.sh:18`) and logs `gh` in with whatever token it is handed (`:29`, `:625`) | E | VERIFIED | | read L11-46; `grep -n 'gh auth login'` gives L625 |
| 55 | "Request speed is visible only as an OpenTelemetry attribute (snapshot fact 15), not on a step record" | E | INACCURATE | Partial. "Not on a step record" is right (no speed key in any step-record key set, snapshot 6a). "Only as an OpenTelemetry attribute" is wrong: the recorded transcript fixture `$A/internal/statusline/testdata/transcript/recorded-real/main_excerpt.jsonl` (Claude Code 2.1.221) carries `speed` in the usage object of all 30 assistant records, value `standard`, and the statusline payload fixture carries a `fast_mode` boolean (`testdata/payload/effort_2_1_281.json:38`). six_sigma_gaps.md gap 7 is right; snapshot fact 15 rests on external documentation. Not confirmed for the pinned 2.1.322 | `jq -r 'select(.type=="assistant") piped to (.message.usage piped to keys piped to join(","))' <fixture> piped to sort piped to uniq -c`; `jq ... .message.usage.speed` |
| 56 | `instance_end` was not observed in this factory | E | VERIFIED | | `grep -c '"instance_end"'` on the four factory step files: 0 each |
| 57 | With no issue link the delivery block sets a plain closing line (L1291), still opens the pull request (L1292) and skips the self-check and lock (L1309-1319) | E | VERIFIED | | read L1279-1322 |
| 58 | `paths.go:13-82` is af's inventory of state locations; af offers no verb for the vault clear or the learned-data clear | E | VERIFIED | | rows 2 and 6; `af telemetry --help` verbs are on, off, status, report, band, usage, compare, rebuild, startup (no clear) |
| 59 | Clearing the cache without the records is undone at the next step close | E | VERIFIED | | `done.go:238-242` (`updateLearnedDigest` after each `step_end` append); rebuild.go L55-60 |
| 60 | MODE has two values | E | VERIFIED | | `grep -nE 'MODE='` (snapshot 3a): only `pr` and `issue` |
| 61 | This repository has no ADRs and no prior design | S6 | VERIFIED | | `ls $ROOT/docs` fails; `.designs/` holds only `2/` |
| 62 | Autonomous settings deny one tool (`$A/internal/claude/config/settings-autonomous.json:3-5`) and hold no web-tool, network or sandbox rule (grep count 0) | S6 | VERIFIED | | `cat -n` of the file (deny list is `AskUserQuestion`); `grep -ciE 'webfetch OR websearch OR network OR sandbox'` = 0 |
| 63 | Its Bash hook checks path containment; its permission-request hook is `af plugin guard-event permission` | S6 | VERIFIED | | settings L8-17 (`af containment-check` on `Bash OR Write OR Edit`), L39-48; `grep -lniE 'curl OR wget OR network' $A/internal/cmd/containment*.go` returns nothing |
| 64 | The vault survives every reset verb, `af sling --agent <name> --reset` included (`$A/USING_MEMORY.md:34-35`) | S6 | VERIFIED | | read L30-37 |
| 65 | Agent mail is delivered at session start (listed as a candidate carry-over channel) | S6 | VERIFIED | | settings-autonomous.json L82 (`af mail check --inject` under SessionStart) |
| 66 | `AF_MEMORY_HOST_DIR` documented at `quickdocker.sh:31-37` | S6 | VERIFIED | | read L31-37 |
| 67 | ADR-019 binds changes to `af`, not a harness that creates its own containers | S6 | VERIFIED | | ADR-019 Decision L51-59 and Scope L70-79 |
| 68 | The bootstrap asks for a token "with repo and read:org scopes" (`quickdocker.sh:16-18`, `:471-478`, `:625`) | S6 | VERIFIED | | read L16-18 and L465-480; L625 |
| 69 | The bootstrap token is a "classic" token that can write to every repository the account can | S6 | VERIFIED | | the script says "Personal Access Token (PAT)" with `repo` and `read:org`; `repo` is a classic-token scope name. The word "classic" is the analysis's, not the script's |
| 70 | Watchdog failure table (`watchdog.go:250-267`) holds HTTP 5xx, connection and LiteLLM signatures and no subscription-limit message | S6 | VERIFIED | Note: the table also holds two model-not-served signatures, and one LiteLLM row (`litellm.RateLimitError`, L263) whose cause text reads "plan window exhausted" (L247). That row matches a gateway error string only; no Claude Code limit message is in the table | read L244-270 |
| 71 | The acting identity is admin on both real repositories (snapshot fact 5) | S6 | VERIFIED | | snapshot 7c |
| 72 | A silent pane is nudged and respawned, up to `recovery.max_attempts` (3 in the tracked `startup.json`) | S6 | VERIFIED | Note: the cap is per `attempt_window_secs` (`$A/USING_RECOVERY.md:291`) | `jq .recovery.max_attempts` = 3; `af watchdog --help` (silence timeout, respawn); `grep -ci nudge watchdog.go` = 16 |
| 73 | `grep -rniE 'weekly limit OR usage limit OR hit your OR session limit'` over `$A/internal`, `$A/hooks`, `$A/cmd` "returns no hit" | S6 | INACCURATE | The grep returns three lines, all in `$A/internal/cmd/install_formulas/rapid-soldesign-plan.formula.toml` (L652, L653, L1183; the installed store copy has the same lines). That formula already detects a usage limit by grepping the last 15 pane lines for `API Error OR reached your .* limit OR usage limit`. Restricted to `*.go` and `*.sh` the grep returns nothing, so the conclusion about the watchdog stands; the limit strings and the pane-capture method are a precedent the design can reuse, and the formula's pattern (`reached your`) differs from the documented messages (`hit your`) | re-ran the grep; `sed -n '652,654p;1183p'` on the formula |
| 74 | `effort_level` on `session_start` and `step_end` is `os.Getenv` of the profile key (`$A/internal/cmd/prime.go:558-564`, `:125`; `done.go:236`) | S6 | VERIFIED | | read each range |
| 75 | A transcript captured from Claude Code 2.1.221 has no effort key in its per-request usage object, across all 30 assistant records of `main_excerpt.jsonl` | S6 | VERIFIED | | `jq` on the fixture: 30 assistant records, one key set (cache_creation, cache_creation_input_tokens, cache_read_input_tokens, inference_geo, input_tokens, iterations, output_tokens, server_tool_use, service_tier, speed); `.version` = 2.1.221 on all |
| 76 | The host reports the effort level at session scope in the statusline payload (`$A/internal/statusline/payload.go:35-36`) | S6 | VERIFIED | | read L28-40 (struct at L34-36) |
| 77 | No tracked profile sets `CLAUDE_CODE_SUBAGENT_MODEL` | S6 | VERIFIED | | `jq` select on `models.json` returns no profile |
| 78 | The cooperative handoff at a step boundary is a recovery rung (`$A/USING_RECOVERY.md:381`) that tokenomics off does not stop; tracked `startup.json` has `recovery.enabled: true`, `step_context.handoff_pct: 75` | S6 | VERIFIED | | read L377-383; `done.go:471` fires on occupancy at or above `HandoffPct` independently of the tokenomics operands; `jq` on `startup.json` |
| 79 | The window gate refuses a launch at `sling.go:244-251` unless `--accept-window` | S6 | VERIFIED | | read L200-256 |
| 80 | The transcript carries `speed` in each request's usage object, value `standard`, in all 30 records | S6 | VERIFIED | | `jq -r '... .message.usage.speed' piped to sort piped to uniq -c`: 30 `standard` |
| 81 | The statusline payload carries a `fast_mode` boolean (`testdata/payload/effort_2_1_281.json:38`) | S6 | VERIFIED | | read L30-42 |
| 82 | The fidelity gate grades through `claude -p` (`$A/hooks/fidelity-gate.sh:287`) | S6 | VERIFIED | | read L284-289; `cmp` shows this file identical to `internal/cmd/install_hooks/fidelity-gate.sh` |
| 83 | The capture is 2.1.221; this machine runs 2.1.322 | S6 | VERIFIED | | fixture `.version`; snapshot 7b; pin at `quickstart.sh:105` |
| 84 | `af sling` starts the agent in a tmux session; the next `af sling` for that agent errors on the active formula | S6 | VERIFIED | | `af sling --help`; `sling.go:700-706` |
| 85 | `instance_end` has one writer, `af done` at the last step (`done.go:702-708`) | S6 | VERIFIED | | `grep -rn EventInstanceEnd` non-test: only `done.go:708` writes it |
| 86 | The formula mails a supervisor at twelve sites (L169, 326, 439, 575, 645, 762, 916, 1286, 1288, 1311, 1315, 1318), several ending in `exit 1` | S6 | VERIFIED | | `grep -c 'af mail send supervisor'` = 12; `grep -n` gives exactly those lines; `exit 1` on L1286, 1288, 1311-1312, 1315, 1318 |
| 87 | `preflight-tests` branches on a failure on the default branch (`:300-308`): fix and push (`:310-318`), or file a bead, mail the supervisor and proceed (`:321-333`) | S6 | VERIFIED | | read L296-336 |
| 88 | The six tracked files were edited again the day they were first tracked (`90bdc3d`, then `bf413de`) | S6 | VERIFIED | | `git log` with ISO dates: 2026-11-29 01:20 UTC and 01:27 UTC; `bf413de` changed `models.json` and `startup.json` |
| 89 | Tracked `startup.json` has `start_dispatch: true`; `af up` then starts the dispatcher (`$A/internal/cmd/up.go:514`); it polls every 300 seconds (tracked `dispatch.json`) | S6 | VERIFIED | | `jq` on both files; read up.go L508-518 |
| 90 | `opus-5-5`, `opus-5-5-high`, `opus-5-5-medium` differ only in the effort key; `sonnet-5-5-high` differs from `opus-5-5-high` only in the model key; `default` differs from `opus-5-5` in three further keys | S6 | VERIFIED | | `jq` key-by-key diff of the four pairs |
| 91 | Six one-word switch files exist at the factory root | S6 | VERIFIED | | snapshot 6d |
| 92 | The pinned build defines sixteen named checks (`telemetry_compare.go:42-57`), among them tokenomics state per arm, nesting comparability, measured-step coverage and run completion | S6 | VERIFIED | | read L36-60; `grep -c 'compareCheck[A-Za-z]* *= "'` = 16 |
| 93 | The source's line citation for the default-branch push has drifted by three lines | S6 | VERIFIED | | push at L315 against the cited 318 |
| 94 | Profiles use undated model names | S6 | VERIFIED | | `jq '[.models[].ANTHROPIC_MODEL] piped to unique'` |
| 95 | af's settings set `DISABLE_AUTOUPDATER` (`settings-autonomous.json:2`) | S6 | VERIFIED | | `cat -n` L2 |
| 96 | The bootstrap installs Claude Code at a checksummed pin (`quickstart.sh:189`) | S6 | VERIFIED | | L189 labels claude's integrity as sha256; the pin and digests are at L105-107 and the verified download at L1330-1367 |
| 97 | `af sling --bare` slings an agent with no task | S6 | VERIFIED | | `af sling --help` |
| 98 | `minimalworker` ships with two steps (`$S/minimalworker.formula.toml:51, 84`) | S6 | VERIFIED | Note: the cited lines are the `id =` lines; the `[[steps]]` headers are L50 and L83 | `grep -c '^\[\[steps\]\]'` = 2; `grep -n '^id = '` |
| 99 | Without a formula there are no step records, no `instance_end` and no fidelity grading | S6 | VERIFIED | | `instance_start` has one writer (`sling.go:837`, at formula instantiation); `instance_end` one (`done.go:708`); the gate exits ok when no step is ready (`install_hooks/fidelity-gate.sh:124-134`) |
| 100 | The `af telemetry compare` bar is defined for five runs per arm | S6 | VERIFIED | | `af telemetry --help`; `protocol.go:25` |
| 101 | `grep -ci busy $SK/scripts/perfeval.py` is 0 | S6 | VERIFIED | | re-ran: 0 (also 0 in SKILL.md) |
| 102 | Gap-charging rules at `$SK/SKILL.md:162-165` | S6 | VERIFIED | | read L160-167 |
| 103 | The formula reacts to repository visibility only at `:1317-1318` | S6 | VERIFIED | | read L1317-1318 |
| 104 | af keeps one step-record file per agent with every run appended | S6 | VERIFIED | | snapshot 6a (`steps/<agent>.jsonl`, several `instance_start` per file) |
| 105 | The skill needs `af root`, `af agents list --json`, `af telemetry status`, `af telemetry report --agent … --json` (`SKILL.md:29-44`) and forbids `af` outside the factory (`:17-21`) | S6 | VERIFIED | | read L15-48 (L33, L40, L42, L43); `af agents list --help` shows `--json` |
| 106 | The skill picks the factory with the most records under `~/af/*` (`:31-33`) | S6 | VERIFIED | | read L31-33 |
| 107 | The skill measures by medians over runs and names model as a confound (rule 5, `:90-92`) | S6 | VERIFIED | | read L86-94 |
| 108 | The skill forbids starting `claude` in the factory environment (`:20-21`) | S6 | VERIFIED | | read L20-21 |
| 109 | The skill stops at the Verdict and applies a lever "only when asked" (`:209-210`) | S6 | VERIFIED | | read L205-212 (heading at L212) |
| 110 | The skill asks for five fresh runs per arm (`:239-240`) | S6 | VERIFIED | | read L239-240 |
| 111 | The word "payload" occurs in neither `SKILL.md` nor `perfeval.py` | S6 | VERIFIED | | `grep -ci payload` = 0 on each |
| 112 | Transcript directory naming at `SKILL.md:274-276` | S6 | VERIFIED | | read L272-277 |
| 113 | `af install` overwrites the store copy on any byte difference | S6 | VERIFIED | | `improvement.go:36-37`; snapshot section 4 |
| 114 | A title or description change turns two agentfactory tests red until the agent is regenerated; generated agent files must not be hand-edited (`SKILL.md:220-232`) | S6 | VERIFIED | | read L220-232; both test functions exist (`internal/cmd/formula_template_drift_test.go`, `identity_parity_test.go`) |
| 115 | The re-hash at `instance_end` is existing architecture (`done.go:702-713`) | S6 | VERIFIED | | read L702-721 (comment L711-714, re-hash L719-721) |
| 116 | macOS-specific handling at `SKILL.md:35-36`; af's bootstrap names Docker (`quickdocker.sh:17`) | S6 | VERIFIED | | read both |
| 117 | The installed af is v0.5.0-1-g54e6f11 | S6 | VERIFIED | | snapshot section 4 and 7b |
| 118 | `agentfactory-evals` `main` is unprotected | S6 | VERIFIED | | snapshot 7c |
| 119 | Formula text is agentfactory source under AGPL-3.0; this repository is MIT | S6 | VERIFIED | | `head -3` of both LICENSE files |
| 120 | A factory image taken after bootstrap starts cleanly in a new container; an af-launched session runs unattended in a home that has only the token (both marked UNVERIFIED by the analysis) | E | UNVERIFIABLE | | needs a container runtime; none here (row 47) |
| 121 | `af telemetry report` reproduces a multi-run report from concatenated per-trial step records with no bead store (marked UNVERIFIED by the analysis) | S6 | UNVERIFIABLE | | about a replay step that does not exist yet |
| 122 | Closed beads, shell history, build caches and test caches carry state between trials (listed "to be checked against the pinned build") | S6 | UNVERIFIABLE | | about a reused eval factory that does not exist yet |
| 123 | The SWE-bench harness grades each diff in a fresh container, from an image holding the repository at its starting commit | E | UNVERIFIABLE-EXTERNAL | | snapshot 8a only |
| 124 | SWE-bench rows carry the task as text in `problem_statement` | E | UNVERIFIABLE-EXTERNAL | | snapshot 8a only |
| 125 | A subscription token is injected by environment variable | E | UNVERIFIABLE-EXTERNAL | | snapshot 8b only |
| 126 | No exit code or structured field is documented for the usage-limit stop; the limit shows as a pane message | S6 | UNVERIFIABLE-EXTERNAL | | snapshot fact 16 and 8b; row 73's formula text is consistent with the pane message |
| 127 | A per-call `model` argument outranks `CLAUDE_CODE_SUBAGENT_MODEL`; `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` overrides it | S6 | UNVERIFIABLE-EXTERNAL | | snapshot 8b only |
| 128 | The documented fast-mode evidence is the OpenTelemetry `speed` attribute with values `fast` or `normal` | S6 | UNVERIFIABLE-EXTERNAL | | snapshot fact 15 and 8b only |
| 129 | In `-p` an API key "is always used when present"; an API key outranks a subscription token | S6 | UNVERIFIABLE-EXTERNAL | | snapshot 8b only |
| 130 | The transcript format "changes between versions" | S6 | UNVERIFIABLE-EXTERNAL | | snapshot 8b only |
| 131 | `claude --bare` skips hooks and accepts only API-key authentication | S6 | UNVERIFIABLE-EXTERNAL | | the flag exists (snapshot 4b); the authentication limit is snapshot 8b only |
| 132 | SWE-bench verdict classes, the two failure flags, caching by run id and instance id, the 1800 s default timeout, the custom-instance path | S6 | UNVERIFIABLE-EXTERNAL | | snapshot 8a only; `swebench` is not installed here |
| 133 | An audit found most of a sampled set of hard Verified problems reject correct fixes; fail-only repositories count a missing test as passed; the dataset licence is not verified | S6 | UNVERIFIABLE-EXTERNAL | | snapshot 8a only |
| 134 | SWE-bench needs Docker and its socket; prebuilt images are x86_64; arm64 is "experimental" | S6 | UNVERIFIABLE-EXTERNAL | | snapshot 8a and fact 3 only |
| 135 | The subscription token lasts one year; a Claude Code start can run the retention sweep over existing transcripts; auto-compaction acts at `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | S6 | UNVERIFIABLE-EXTERNAL | | snapshot 8b (the sweep-at-start is NOT VERIFIED there); the profile key itself is present (snapshot 6c) |
| 136 | GitHub behaviours the analyses mark UNVERIFIED: a fork offers its parent as pull-request base; a mention creates a cross-reference event; a pull request cannot be deleted; an unreferenced commit may become unretrievable; token types and scoping | E, S6 | UNVERIFIABLE-EXTERNAL | | not checked by the analyses and not checkable in this repository |

### External-documentation claims

| # | Claim | Source File | Which analyses depend on it |
|---|---|---|---|
| 123 | SWE-bench grades in a fresh container from an image at the starting commit | E | Elevation Phase 0 row 1 (the "simpler system" for Candidate 0); six-sigma gap 11 |
| 124 | The task travels as `problem_statement` text | E | Elevation Phase 0 row 5 and Candidate 3 |
| 125 | Subscription token by environment variable | E | Elevation Candidate 0 Q2; six-sigma gaps 7 and 29 |
| 126 | The usage limit has no documented machine-readable signal | S6 | Six-sigma gaps 4 and 36 |
| 127 | Sub-agent model precedence and the FORCE variable | S6 | Six-sigma gap 6 (c) and its ideal state |
| 128 | OpenTelemetry `speed` with `fast` or `normal` | S6 | Six-sigma gap 7; elevation Candidate 2 Q2 (row 55) |
| 129 | API key precedence, and `-p` always using a key | S6 | Six-sigma gap 7 (billing path through the grader) |
| 130 | Transcript format changes between versions | S6 | Six-sigma gaps 7 and 36 |
| 131 | `claude --bare` is API-key only | S6 | Six-sigma gap 15 |
| 132 | SWE-bench verdict classes, flags, cache key, timeout, custom instances | S6 | Six-sigma gaps 16 and 18 |
| 133 | Flawed-test audit, fail-only repositories, dataset licence | S6 | Six-sigma gaps 17 and 19 |
| 134 | Docker requirement, x86_64 images, arm64 experimental | S6 | Six-sigma gaps 11, 29 and 35 |
| 135 | Token lifetime, retention sweep at start, auto-compaction point | S6 | Six-sigma gaps 6 (d) and 29; elevation ownership row "Skill text" quotes the skill's own warning, which is verified as skill text (row 33) |
| 136 | GitHub fork, cross-reference, deletion, commit-retention and token-scope behaviours | E, S6 | Elevation Candidate 1 and "What the invariant demands on the remote"; six-sigma gaps 3 and 30 |

### Cross-analysis contradictions

The other verifier's report is "none", so only the two files in scope are compared.

1. **Where request speed is visible (a real contradiction).**
   - elevation_assessment.md, Candidate 2 Q2: speed "is visible only as an OpenTelemetry attribute
     (snapshot fact 15)".
   - six_sigma_gaps.md, gap 7: the transcript carries `speed` in each request's usage object, value
     `standard`, and the statusline payload carries a `fast_mode` boolean.
   - **The code supports six_sigma_gaps.md.** Command:
     `jq -r 'select(.type=="assistant") | .message.usage.speed' $A/internal/statusline/testdata/transcript/recorded-real/main_excerpt.jsonl | sort | uniq -c`
     prints `30 standard`; `sed -n '38p' $A/internal/statusline/testdata/payload/effort_2_1_281.json`
     prints the `fast_mode` line. Snapshot fact 15 is wrong on the word "only"; it rests on external
     documentation that names no transcript field. Limit of this finding: the fixture is Claude Code
     2.1.221 and the pin is 2.1.322, and af's own code reads neither field (row 35), so the design
     must re-capture the vocabulary on the pinned version, as gap 7 already says.

2. **Fast mode "no site" against the `fast_mode` fixture (compatible, with a caveat).**
   - elevation_assessment.md, Ownership Map: the fast-mode grep "returns nothing".
   - six_sigma_gaps.md, gap 7: cites `testdata/payload/effort_2_1_281.json:38`.
   - Both hold. The elevation grep returns nothing only with `testdata/` excluded; with only
     `_test.go` excluded it returns the three fixture lines of row 35. No production file reads the
     field, so "AC-4.2 has no owner inside af" stands.

3. **How many input forms MODE=issue covers (elevation against the snapshot and against itself).**
   - elevation_assessment.md, "Correction to the snapshot": "MODE=issue covers four input forms".
   - elevation_assessment.md, Phase 0 row 5, and the snapshot's fact 8: four forms in all, the last
     three MODE=issue.
   - **The code supports three.** Command: `sed -n '110,150p' $S/fable-implement.formula.toml`
     (pull request link is MODE=pr at L113-115). The elevation's statement that the snapshot denies
     a plain-text mode is stale (row 13); six_sigma_gaps.md makes no claim on this point.

4. **Checked and found consistent** (same code, different citations):
   - The 16 compare checks: elevation cites the function (`telemetry_compare.go:365-385`), six-sigma
     the constants (`:42-57`). Both are right.
   - The `instance_end` writer: elevation `done.go:706-720`, six-sigma `:702-708` and `:702-713`.
     One block, L702-725.
   - The grader launch: elevation `internal/cmd/install_hooks/fidelity-gate.sh:287`, six-sigma
     `hooks/fidelity-gate.sh:287`. Two byte-identical files (`cmp`).
   - The vault and reset: elevation `reset.go:34-36`, six-sigma `USING_MEMORY.md:34-35`. Both say
     reset spares the vault.
   - The bootstrap token: both quote the same phrase from `quickdocker.sh`.

## Dimension analyses (verification-dimensions.md)

Scope: `api.md`, `data.md`, `ux.md`, `scale.md`, `security.md`, `integration.md`, `audit.md`,
`conflicts.md`, `dependencies.md`. Checked 2026-11-29 (02:45 to 02:55 UTC) against the real files.
Path shorthand: `$A` = `/home/dev/projects/agentfactory` · `$S` =
`/home/dev/af/agentfactory-evals/.agentfactory/store/formulas` · `$SK` =
`/home/dev/af/agentfactory-evals/.claude/skills/perfeval-agent` · `$F` =
`/home/dev/af/agentfactory-evals` · `$ROOT` = this worktree · `$T` = one main-session transcript
written by Claude Code 2.1.322 under `/home/dev/.claude/projects/` (937 records; read by absolute
path with `jq`, key names and counts only, no value printed or copied).
Every "read" below is `sed -n` or `grep -n` on the absolute path. Inside table cells a regex
alternation bar is written OR and a shell or jq pipe is written "piped to". `audit.md` Tables B
and C (verbatim requirement text) were not extracted. `pro-data/` was not opened except
`README.md`, from which only line counts were taken.

### Summary
- Total claims checked: 101
- Verified: 83
- Inaccurate: 3 (with corrections)
- Unverifiable: 2 (excluded)
- Unverifiable-external (documentation outside the repo): 13 (listed below)

INACCURATE rows: 12 (api.md), 33 (data.md), 79 (integration.md). None overturns a recommended
option. Row 33 removes an open item: an `instance_end` record now exists in this factory and its
key set is in the Correction column.
Rows classed VERIFIED that carry a note in the Correction column: 19, 23, 24, 34, 44, 49, 50, 51,
65, 67, 71, 77, 78.
Two items the analyses marked [UNVERIFIED] are settled by the code and need no spike: the JSON key
of the input digest is `sling_digest` (row 34), and bead ids are `af-` plus 8 random hex
characters (row 71).

### Claim Details

| # | Claim | Source File | Classification | Correction (if inaccurate) | How verified |
|---|---|---|---|---|---|
| 1 | The repository holds no code; every component, path and module named is a proposal ("Nothing below exists", "Nothing here exists yet") | api.md, data.md, integration.md, dependencies.md | VERIFIED | | `git ls-files` piped to `grep -cE '\.(go OR py OR sh OR js OR ts OR toml)$'` = 0; `[ -e ]` on `evals`, `evals.toml`, `agentfactory.pin`, `private-markers.txt`, `docker`, `src`, `items`, `configs`, `cycles`, `predictions`, `results`, `dashboard`, `tests`, `.github`, `var`, `prices`: none exists |
| 2 | `tomllib` needs Python 3.11+ (`$SK/SKILL.md:222`); `perfeval.py` is Python | api.md | VERIFIED | | read SKILL.md L219-224 (the phrase is on L222); `python3` here is 3.12.3 and imports `tomllib` |
| 3 | agentfactory's base image is `ubuntu:24.04` (`$A/Dockerfile:1`), whose Python is 3.12 (`$A/Dockerfile:33-37` comment) | api.md, integration.md | VERIFIED | | read Dockerfile L1 and L30-40 (comment L33-38, distro `python3` installed L39-40) |
| 4 | No container runtime exists on the machine this design was written on (snapshot section 5) | api.md, integration.md | VERIFIED | | `command -v` for docker, podman, nerdctl, colima: all absent |
| 5 | `af telemetry compare` voids on a model difference (`$A/internal/cmd/telemetry_compare.go:374`) | api.md | VERIFIED | | read L370-376 (model check on L374); `af telemetry --help` ("a failed precondition voids") |
| 6 | The skill allows a lever to "move, pipeline or shard a check" (`$SK/SKILL.md:235`) | api.md | VERIFIED | | read L233-236 |
| 7 | `af formula show --json` exists | api.md | VERIFIED | | `af formula show --help` |
| 8 | `gh auth login --with-token` fed on standard input is the mechanism the bootstrap uses (`$A/quickdocker.sh:625`) | api.md | VERIFIED | | read L622-637 |
| 9 | A profile is "a plain map of environment exports" and a launch emits its keys (`$A/USING_MODELS.md:20-21`) | api.md | VERIFIED | | read L18-23 |
| 10 | `af sling` has `--agent`, `--model`, `--input-digest`, `--accept-window`, `--reset`; the input digest is recorded on `instance_start` | api.md, data.md | VERIFIED | | `af sling --help`; `$A/internal/cmd/sling.go:861` sets the digest field on the `instance_start` event |
| 11 | Without `--accept-window`, `af sling` refuses a profile whose context window falls short; `af sling` runs its own window check | api.md, integration.md | VERIFIED | | read sling.go L240-252 (gate skipped only with `--no-launch` or `--accept-window`); help text of the flag |
| 12 | The tracked `models.json` "was edited the day after it was tracked (`bf413de`, snapshot Decision History)" | api.md | INACCURATE | It was edited about seven minutes after it was first tracked, on the same UTC day. `90bdc3d` (first tracks the file) is 2026-11-29T01:20:43Z; `bf413de` is 2026-11-29T01:27:58Z (author-local 2026-11-28 20:27 -05:00, which is why the snapshot's `--date=short` log shows 11-28 for the later commit). The point drawn from it (the file can change under an id) stands | `TZ=UTC git log --no-walk --format='%h %aI %cd' --date=iso-local 90bdc3d bf413de`; `git log --diff-filter=A -- .agentfactory/models.json` |
| 13 | The five allow-listed profile keys (`ANTHROPIC_MODEL`, `CLAUDE_CODE_EFFORT_LEVEL`, `CLAUDE_CODE_SUBAGENT_MODEL`, `CLAUDE_CODE_MAX_CONTEXT_TOKENS`, `CLAUDE_CODE_AUTO_COMPACT_WINDOW`) are all in snapshot 6c or 6g | api.md | VERIFIED | | `jq` on the tracked `models.json`: four of them are profile keys; `CLAUDE_CODE_SUBAGENT_MODEL` is in no profile and appears only as an environment variable name (snapshot 6g) |
| 14 | `fable-implement` is assigned the Opus 5.5 `high` profile today; the environment maps of `opus-5-5-high` and `opus-5-5-medium` both exist in the tracked `models.json` | api.md | VERIFIED | | `jq '.agents["fable-implement"]'` = `opus-5-5-high`; both profiles have the same four keys |
| 15 | No profile exists today for the weakest model, for a sub-agent-only row or for the no-formula row (snapshot fact 11) | api.md | VERIFIED | | `jq`: 0 profiles carry `CLAUDE_CODE_SUBAGENT_MODEL`; 0 profile names match `haiku OR low` |
| 16 | The tracked `.gitignore` is the Go template with `pro-data/` and `IMPLREADME.md` lines; `var/` and `evals.local.toml` are still to add | api.md, integration.md | VERIFIED | | read `.gitignore` L1-8; `grep -n` gives L37 and L40; `grep -c` for `var/` and `evals.local.toml` = 0 |
| 17 | `pro-data/README.md` defines the busy-time column and the silence it removes | api.md, data.md | VERIFIED | | `grep -ci busy` on the README = 2 lines, both also matching `silence OR gap OR idle OR second`; counts only, nothing copied |
| 18 | The inventory of state locations belongs to agentfactory (`$A/internal/config/paths.go:13-82`) | data.md, security.md | VERIFIED | | `grep -nE '^func '` on paths.go: path constructors L13-39, L46, L58, L62, L72, L82 |
| 19 | The `observed` identity fields (`formula_digest` at start and end, `af_version`, `af_commit`, `checkout_commit`, `tokenomics_state`, input digest) come from the run's `instance_start` and `instance_end` records (`$A/internal/cmd/sling.go:835-862`, `$A/internal/cmd/done.go:706-720`) | data.md | VERIFIED | Note: only `formula_digest` is on both records. `af_version`, `af_commit`, `checkout_commit`, `tokenomics_state` and the input digest are on `instance_start` only; `instance_end` adds `base_commit` (done.go L725) | read sling.go L833-864 and done.go L700-726; key sets by `jq` on `$F/.agentfactory/telemetry/steps/*.jsonl` |
| 20 | `host_version` is on `step_end` records | data.md | VERIFIED | | `$A/internal/telemetry/event.go:293`; snapshot 6a key sets |
| 21 | `effort_level` is on `session_start` and `step_end`; `gate_flags` is on step records | data.md | VERIFIED | | `jq` key sets of the four factory step files |
| 22 | Transcript records of Claude Code 2.1.322 carry a `version` field | data.md | VERIFIED | | `$T`: 500 of 937 records have the key, and all 500 equal 2.1.322 (`jq -c 'select(.version=="2.1.322")'` piped to `wc -l`) |
| 23 | Request records exist as their own record type and carry `params.model` and `params.output_config.effort`, in the main and sub-agent transcripts | data.md | VERIFIED | Note: checked on the main transcript only; no sub-agent transcript was opened (one-file rule) | `$T`: 101 records have `params`; all 101 have `params.model` and `params.output_config.effort`; they share one `type` value and no record of that type lacks `params`; `params` keys are betas, context_management, max_tokens, model, output_config, thinking |
| 24 | Response records carry `message.usage.speed`; the only value seen was `standard`; so request speed does not need the OpenTelemetry backend | data.md, conflicts.md | VERIFIED | Note: this confirms on 2.1.322 what snapshot fact 15 records as "not confirmed for the 2.1.322 installed here" | `$T`: 220 records have `message.usage`; all 220 have `speed`; all 220 equal `standard` |
| 25 | Response records carry `message.usage.output_tokens_details.thinking_tokens` | data.md | VERIFIED | | `$T`: the key is present on all 220 usage-bearing records |
| 26 | A `session-owner` record carries `accountUuid` and `organizationUuid` | data.md | VERIFIED | | `$T`: 54 records of that type; their key set is accountUuid, organizationUuid, sessionId, type |
| 27 | A session's transcript tree has `subagents/` and `tool-results/` | data.md | VERIFIED | | `ls` of the session directory beside `$T`: both exist (8 sub-agent transcripts, 6 tool-result entries) |
| 28 | Recovery log path (`$A/internal/cmd/recovery.go:272`) | data.md | VERIFIED | | read L268-276 (`.runtime/recovery_log.jsonl`, function at L271-273) |
| 29 | Each agent has its own fidelity log | data.md | VERIFIED | | `af fidelity --help` L15 (`.runtime/fidelity_log.jsonl` in the agent's directory) |
| 30 | `af telemetry report --agent <agent> --json` and `af telemetry status --json` exist | data.md, integration.md | VERIFIED | | `af telemetry --help`; `$A/internal/cmd/telemetry.go:159-165` routes `--json` for status and report |
| 31 | `tarfile` with xz is in the Python standard library | data.md | VERIFIED | | `python3 -c 'import tarfile, lzma'`; `w:xz` is a documented mode in 3.12.3 |
| 32 | The Claude Code version is fixed by the agentfactory pin (`$A/quickstart.sh:105`) | data.md, integration.md, dependencies.md | VERIFIED | | read L103-108 (version on L105, digests L106-108) |
| 33 | "`instance_end` has never been observed in this factory (snapshot fact 14), so its JSON fields are known only from `done.go`" | data.md (R2.2); integration.md S3 leans on the same fact | INACCURATE | Stale. One `instance_end` record exists: `$F/.agentfactory/telemetry/steps/rootcause-all.jsonl`, written 2026-11-29T02:32:31Z (nine minutes before data.md was last saved). Its keys: agent, base_commit, event, formula, formula_digest, instance_id, model, model_source, session_id, step_id, step_seq, step_title, ts, v, verb, verb_ms, worktree_id. The shape can be taken from this record; spike S3 is still needed for a run slung with `--input-digest` | `grep -c '"instance_end"'` on the four step files: 0, 0, 0, 1; `jq -r 'select(.event=="instance_end") piped to keys piped to join(",")'` |
| 34 | No run in this factory passed an input digest, so the JSON key it is recorded under was not observed [UNVERIFIED in the analysis] | data.md (R2.3) | VERIFIED | Note: the key is knowable without a run. It is `sling_digest`, not `input_digest` (`$A/internal/telemetry/event.go:379`; the comment at L368-378 says the name avoids a banned substring). Parsers and fixtures should use that name | `grep -c sling_digest` and `grep -c input_digest` on the four step files: 0 each; read event.go L364-380 |
| 35 | `pro-data/manifest.json` exists | data.md | VERIFIED | | `[ -f ]` on the absolute path; not opened |
| 36 | References to `elevation_assessment.md`: Verdict "Required (Candidate 0)", the invariant "nothing a trial can write is readable by a later trial", Candidate 1 needing "an operator action", the "Fallback boundary", the spike as "first build step", Candidates 2, 3 and 5 | api.md, data.md, ux.md, scale.md, security.md, integration.md | VERIFIED | | `grep -cE` for each phrase in the assessment = 1; candidate rows 0 to 5 at L83-88; "Deletion ledger", "Addition ledger" and "Category eliminated?" are column heads of the table at L81 |
| 37 | verification.md holds ten numbered readings, and readings 1, 2, 3, 4, 5, 6, 9 and 10 say what the dimension files cite them for | api.md, data.md, scale.md, integration.md | VERIFIED | | read verification.md L16-31 |
| 38 | agentfactory's bootstrap gives a factory container 16 GB of memory (`$A/quickdocker.sh:45`, `:601`) | scale.md | VERIFIED | | read L44-46 and L598-610 |
| 39 | The bootstrap "may take a few minutes" by its own message (`$A/quickdocker.sh:714`) | scale.md | VERIFIED | | read L710-718 |
| 40 | `af` composes the `claude` command line itself and launches the agent with every permission check bypassed (`$A/internal/session/session.go:757`) | scale.md, security.md | VERIFIED | | read L745-762; `grep -rn dangerously-skip-permissions $A/internal` (non-test): session.go:757 is the only launch site |
| 41 | `claude` 2.1.322 has `--max-budget-usd`, `--settings`, `--print`, `--output-format`, `--model`, `--effort`, `--dangerously-skip-permissions` (snapshot 4b) | scale.md, security.md, integration.md | VERIFIED | | snapshot 4b (recorded `claude --help` lines); `claude` was not started, because the skill warns that a launch in the factory environment can purge transcripts |
| 42 | The watchdog's silence timeout defaults to 300 seconds | scale.md, conflicts.md | VERIFIED | | `af watchdog --help` |
| 43 | "no local transcript holds" a usage-limit message | scale.md | UNVERIFIABLE | | cannot be tested by search: the message texts are quoted in `codebase-snapshot.md` 8b, so every session that read the snapshot (this one included) now holds them as quoted text |
| 44 | The acting GitHub identity has admin on both real repositories; `agentfactory-evals` `main` has no protection; both repositories are public; `agentfactory` `main` requires a pull request | security.md, integration.md, audit.md | VERIFIED | Note: from the recorded `gh api` output of snapshot 7c, not re-queried. The `agentfactory` ruleset has a repository-role bypass, so "requires a pull request" does not bind an admin token | snapshot 7c; origin URL in `$A/.git/config` |
| 45 | The agent has passwordless sudo in the container (`$A/Dockerfile:55-56`) | security.md | VERIFIED | | read L54-57 |
| 46 | `af` offers no verb to empty the vault (`$A/internal/cmd/memory.go:103-208`) | security.md, integration.md | VERIFIED | | `grep -nE 'Use: +"'` gives add, list, show, graduate, expire, pin, unpin, import, export, status, check at L103-208; `grep -cE 'Use: +"(delete OR clear OR purge OR rm OR remove OR wipe OR reset)'` = 0 |
| 47 | The bootstrap verifies its downloads by checksum, for example the Claude Code pin (`$A/quickstart.sh:105-106`) | security.md | VERIFIED | | read L103-108 |
| 48 | Claude Code does not update itself inside a factory (`$A/quickstart.sh:547`) | security.md | VERIFIED | | read L543-549 (managed setting `DISABLE_AUTOUPDATER`) |
| 49 | Files under `.designs/` are tracked; `source.md` and `audit.md` stay unstaged | security.md, audit.md | VERIFIED | Note: `verification.md` also holds verbatim requirement text and is also untracked; the two analyses do not name it | `git ls-files .designs` (17 files); `git status --porcelain .designs` lists audit.md, source.md, verification.md as untracked |
| 50 | "The existing tracked files are six factory configuration files, `.gitignore`, `LICENSE` and `README.md`" | integration.md | VERIFIED | Note: true of `origin/main` (nine files). This branch also tracks 17 files under `.designs/2/` and 22 under `.analysis/2/` (a root-cause analysis); all are documents, none is code | `git ls-tree -r --name-only origin/main`; `git ls-files` (48 files) |
| 51 | `quickdocker.sh` prompts (`$A/quickdocker.sh:499`, `:540`), runs the bootstrap on a terminal (`:716`), and names one container per repository | integration.md | VERIFIED | Note: both cited prompts are conditional. L499 is reached only with the iOS platform option and no build host; L540 only when a container of that name already exists. A third prompt (L478, the token) is skipped when `GH_TOKEN` or `GITHUB_TOKEN` is set. The unconditional blocker for an unattended run is `docker exec -it` at L716 | read L466-502, L536-548, L710-718; `grep -n 'read -r'`; container name from the repository path at L430 |
| 52 | ADR-022 makes the vault durable by design (Decision L26-48) | integration.md | VERIFIED | | `grep -nE '^## '` on the ADR: Decision at L26, next heading L49; read L26-34 |
| 53 | Commit `54e6f11` is the build installed on this machine | integration.md | VERIFIED | | `$A/.git/HEAD` points at `refs/heads/main`, whose hash starts `54e6f114fd54`; that it exists in the public repository is snapshot 7b, not re-queried |
| 54 | 26 formulas ship at this pin (`internal/cmd/install_formulas/`); `tdd-implement` is not among them | integration.md, audit.md | VERIFIED | | `ls` piped to `wc -l` = 26 in the clone and 26 in `$S`; `grep -c tdd-implement` on both listings = 0 |
| 55 | The pin's `Dockerfile` (`$A/Dockerfile:1-61`) gives the base system, `gh`, Go, Python 3.12, Node and user `dev` | integration.md | VERIFIED | | `wc -l` = 61; `gh` L17, Go L22-31, Python L33-40, Node L48-52, user L55 |
| 56 | `af` is built from source by the bootstrap (`$A/quickstart.sh:3587`) | integration.md | VERIFIED | | read L3582-3590 (comment L3587, call L3588) |
| 57 | Factory initialisation is `af install --init` at `$A/quickstart.sh:1802-1803` | integration.md | VERIFIED | | read L1798-1806 |
| 58 | `quickstart.sh` configures the first git repository it finds under `~/af` (`$A/quickstart.sh:49`, `:1775-1789`) | integration.md | VERIFIED | | read L45-52 and L1772-1791 (it returns an error when none is found) |
| 59 | `af install` overwrites the store copy of a formula on any byte difference | integration.md | VERIFIED | | `af improvement --help` L12 |
| 60 | ADR-015 makes the store copy the formula a factory runs | integration.md | VERIFIED | | ADR-015 Decision L58-115; L107 names the store directory as the runtime lookup in a target project |
| 61 | `quickstart.sh` is written for a running container and starts tmux-hosted services | integration.md | VERIFIED | | `grep -n 'tmux new-session'`: L2636, L2645, L3011, L3132 |
| 62 | The formula's lock step is skipped for a private repository (`$S/fable-implement.formula.toml:1317-1318`) | integration.md | VERIFIED | | read L1315-1319 (lock only when visibility is PUBLIC) |
| 63 | The bootstrap logs `gh` in from standard input and configures git (`$A/quickdocker.sh:625-635`) | integration.md | VERIFIED | | read L622-637 (login L625, `gh auth setup-git` L635) |
| 64 | The push to the default branch is on the formula's quick-fix path (`$S/fable-implement.formula.toml:310-316`) | integration.md | VERIFIED | | read L308-318 (push at L315) |
| 65 | Both review formulas use the pull request's reviews and review-comments endpoints (`$S/fable-review.formula.toml:1125`, `:1181`; `$S/ultra-review.formula.toml:360`, `:764`) | integration.md | VERIFIED | Note: `ultra-review` L360 reads earlier reviews; its own review is posted at L725. The read-back commands of both formulas select `path` and `line` (fable-review L1181, ultra-review L764, and L789 posts with `path` and `line`), which is evidence for the point the analysis marks [UNVERIFIED] | read each line; `grep -nE 'gh api .*pulls/.*/(reviews OR comments)'` on both files |
| 66 | `rootcause-all` writes `rootcause_analysis.md` (`$S/rootcause-all.formula.toml:302`) | integration.md | VERIFIED | | read L300-304 |
| 67 | `design-v7` requires a traceability section in `design-doc.md` (`$S/design-v7.formula.toml:1521`, `:2138`); `design-plan-impl` writes `implementation_plan_outline.md` (`$S/design-plan-impl.formula.toml:1018`) | integration.md | VERIFIED | Note: the outline sits in an `implementation-plan/` subdirectory of the design directory (L1018) | read each range |
| 68 | `fable-implement` input forms: issue link (`:147-148`), problem file (`:149`), inline text (`:150`) | integration.md | VERIFIED | | read L146-150 |
| 69 | The skill reads one step-record file, one report file and any number of transcript roots (`$SK/scripts/perfeval.py:1022-1027`) and expects a factory root under `~/af/<project>` (`$SK/SKILL.md:23-45`) | integration.md | VERIFIED | | read perfeval.py L1015-1035 (`--report` L1022, `--steps-log` L1025, `--transcripts` with append L1027); SKILL.md L17-25 |
| 70 | `af` builds report rows from step records (`$A/internal/cmd/telemetry.go:439`); the report envelope is at `$A/internal/cmd/telemetry_json.go:96-99` | integration.md | VERIFIED | | read telemetry.go L430-445 and telemetry_json.go L90-102 (fields v, state, rows, stats) |
| 71 | Instance ids are bead ids (`$A/internal/cmd/sling.go:994`); worktree ids are random (`$A/internal/worktree/worktree.go:399-402`) | integration.md | VERIFIED | Note: a bead id is `af-` plus the first 8 hex characters of a random UUID (`$A/py/issuestore/store.py:30-31`), so two factories can collide, with low probability. The builder's collision check is needed | read sling.go L988-997 and worktree.go L395-404; `grep -n` on store.py |
| 72 | The skill warns never to run `claude` in the factory environment because a launch can purge transcripts (`$SK/SKILL.md:19-21`) | integration.md, conflicts.md | VERIFIED | | read L17-21 |
| 73 | `perfeval.py` has `steps`, `tokens` and `selftest` commands and a `--json` option (`$SK/scripts/perfeval.py:1029`) | integration.md | VERIFIED | | `grep -nE 'add\("'`: steps L1032, runs L1034, children L1040, tokens L1042, time L1045, gate L1049; selftest L1056; `--json` L1029 |
| 74 | The skill applies a lever "only when asked" (`$SK/SKILL.md:209-212`); a formula candidate is the edited store copy (`$SK/SKILL.md:214-219`) | integration.md | VERIFIED | | read L205-219 |
| 75 | A generated agent identity marks gate steps by their titles and embeds the formula's description; the skill tells an editor to keep titles and description consistent | integration.md, conflicts.md | VERIFIED | | the generated `CLAUDE.md` of `design-v7` (gate note "detected by title heuristic"; the formula overview embedded); SKILL.md L220-221 and L229-232 |
| 76 | A new factory has no tokenomics switch file, which leaves the effort arm off (`$A/USING_MODELS.md:101-103`) | integration.md | VERIFIED | | read L97-105; `$A/internal/cmd/telemetry_attribution.go:68-78` |
| 77 | The improvement hook is never seeded by initialisation; the fidelity gate ships on | integration.md | VERIFIED | Note: the starter `startup.json` in the source clone carries `improvement: "on"`, and `af up` applies it (`$A/internal/cmd/up.go:476`). The absence of the switch file therefore holds only while `af up` is never run in a trial factory, which supports posture option A and makes the launch assertion necessary | `af improvement --help` L7; `af fidelity --help` L5; `jq` on `$A/.agentfactory/startup.json` |
| 78 | `af install --agents` turns telemetry recording on | integration.md | VERIFIED | Note: the same command re-runs the whole of `quickstart.sh` non-interactively, stops all agents, needs an already initialised factory, and refuses inside an af-managed agent session (`af install --help` L17-39). Relevant to the cost and order of the L3 build and to spike S1 | `af install --help` |
| 79 | Posture option C: "Everything `af up` starts", where "Manager and supervisor are model sessions that spend from the same limit" | integration.md | INACCURATE | Partial. A bare `af up` is driven by `startup.json`. With the starter configuration of the source clone (`agents: ["manager"]`, `start_dispatch: true`) it starts the manager, the dispatcher and the watchdog; the supervisor is provisioned but not started. It also applies `improvement: "on"`. The option is still not recommended, for more reasons than the analysis gives | `af up --help` L1-14; `jq '{agents, start_dispatch, improvement}' $A/.agentfactory/startup.json`; up.go L476 |
| 80 | The six tracked `.agentfactory/*.json` files configure the developing factory (commits `90bdc3d`, `bf413de`); a trial factory's configuration can be built from the pin's own starter configuration | integration.md | VERIFIED | | `git log` on the two commits; `$A/internal/cmd/install.go:206-211` seeds starter configs from the source clone; ADR-028 L25-40 |
| 81 | ADR-019 does not constrain what a new container is created with (investigation-notes.md row 6); ADR-020 makes agent installation explicit (`af install --agents`); ADR-018 forbids tests that disturb a running factory | integration.md | VERIFIED | | ADR-019 L70-79; ADR-020 L32-45; ADR-018 title and Decision at L89; investigation-notes.md L18 |
| 82 | The `perfeval-agent` skill ships with agentfactory | integration.md | VERIFIED | | `cmp` of `SKILL.md` and `scripts/perfeval.py` between `$A/.claude/skills/perfeval-agent` and `$SK`: identical |
| 83 | There are 44 constraints, split over five tables | audit.md | VERIFIED | | `grep -oE` of constraint ids in verification.md piped to `sort -u` piped to `wc -l` = 44; the five header rows hold 11, 11, 9, 9 and 4 ids |
| 84 | Line 1057 of source.md is the heading the acceptance criteria sit under | audit.md | VERIFIED | | `sed -n '1055,1058p'` (L1057 is the Requirements heading) |
| 85 | The repository is already public and MIT-licensed | audit.md | VERIFIED | | `head -1 LICENSE`; visibility from snapshot 7c |
| 86 | Profiles exist today for four of the five rows of the source's table | audit.md, conflicts.md | VERIFIED | | `jq`: `opus-5-5` is xhigh, `opus-5-5-high`, `opus-5-5-medium` and `sonnet-5-5-high` exist; no no-formula row |
| 87 | The matrix has fifteen pairs: thirteen tensions, one direct conflict, one with none | conflicts.md | VERIFIED | | counted in conflicts.md: T1 to T13, X1, N1; six dimensions give 15 pairs |
| 88 | Runtime-dependent facts the analyses mark [UNVERIFIED]: the watchdog runs without `af up`; `quickstart.sh` completes inside an image build step; an imaged factory starts cleanly; factory hooks fire for a bare session in a factory directory | integration.md, scale.md | UNVERIFIABLE | | need a container runtime or a trial run; none here (row 4). `af watchdog` is a command of its own (`af watchdog --help`), which is all that can be said without running it |
| 89 | SWE-bench harness: Python 3.10 or later, needs Docker, 120 GB of disk recommended, prebuilt images are x86_64, local builds with `--task-repo`, version 5.0.2 | api.md, scale.md, integration.md, dependencies.md | UNVERIFIABLE-EXTERNAL | | snapshot 8a only; `swebench` is not installed here |
| 90 | SWE-bench outcomes are not binary; a per-test report exists; a repeated run id returns the first verdict; grading runs in the instance's own fresh container; some log parsers count a missing test as a pass; the hosted service needs a key | scale.md, integration.md | UNVERIFIABLE-EXTERNAL | | snapshot 8a only |
| 91 | Dataset facts: the Verified licence is not verified; Multilingual is MIT; every Verified issue predates the models under test; the `difficulty` column; published per-instance results; only two other public sets have 2026 issues | data.md, integration.md | UNVERIFIABLE-EXTERNAL | | snapshot 8a and fact 4 only |
| 92 | `claude setup-token` and `CLAUDE_CODE_OAUTH_TOKEN` are the documented way to run on a subscription in a container; on macOS the credentials are in the Keychain | api.md, ux.md, security.md | UNVERIFIABLE-EXTERNAL | | snapshot fact 17 and 8b only |
| 93 | `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_BASE_URL` and the cloud-provider selectors each outrank the subscription token and bill elsewhere (cited to snapshot fact 17) | api.md, security.md | UNVERIFIABLE-EXTERNAL | Note: the snapshot lists the API key, the auth token, `apiKeyHelper` and the cloud-provider variables as outranking. It does not say so of `ANTHROPIC_BASE_URL`; refusing that key is a design choice, not a cited fact | snapshot fact 17 and 8b only |
| 94 | `CLAUDE_CODE_DISABLE_FAST_MODE=1` forces fast mode off; the value `usage.speed` takes for a fast request | api.md, data.md, security.md, integration.md | UNVERIFIABLE-EXTERNAL | | snapshot fact 15 and 8b only; no fast request exists in `$T` (row 24) |
| 95 | Transcript retention is 30 days by default; `CLAUDE_CONFIG_DIR` moves the transcript root; the transcript format is internal and changes between versions | data.md, integration.md | UNVERIFIABLE-EXTERNAL | | snapshot 8b only |
| 96 | How Claude Code signals the usage limit to an unattended run is not documented; the limit message texts; no non-interactive usage query; whether `--max-budget-usd` caps a subscription session | scale.md | UNVERIFIABLE-EXTERNAL | | snapshot fact 16 and 8b only |
| 97 | All candidate models default to a 1M-token window; sub-agents follow the main session's model unless a sub-agent model is set | api.md | UNVERIFIABLE-EXTERNAL | | snapshot fact 12 and 8b only (the two context keys themselves are in the tracked profiles, row 13) |
| 98 | A settings deny rule can cover both web tools; Claude Code and `gh` work through an egress proxy | security.md | UNVERIFIABLE-EXTERNAL | | marked [UNVERIFIED] by the analysis; the `--settings` flag exists (row 41) |
| 99 | GitHub behaviour: a classic token of any identity can open an issue or a fork pull request on any public repository; fine-grained and App tokens can be confined to an organisation or one repository; App token lifetime; a pull request cannot be deleted; repository creation and deletion limits; public repositories are readable anonymously | security.md, scale.md, conflicts.md | UNVERIFIABLE-EXTERNAL | | GitHub's behaviour; not checkable in this repository |
| 100 | Docker behaviour: the runtime socket is root-equivalent on the host; `docker commit` keeps the container's environment; `docker pause`; `docker cp` and `docker exec` streams; an internal network whose only exit is a proxy | api.md, ux.md, security.md, conflicts.md | UNVERIFIABLE-EXTERNAL | | Docker's behaviour; no runtime here |
| 101 | Whether a stock macOS has `make`, `jq` or Python 3.11+; whether hosted macOS runners offer a container runtime | api.md, integration.md | UNVERIFIABLE-EXTERNAL | | marked [UNVERIFIED] by the analyses; no macOS machine here |

### External-documentation claims

| # | Claim | Source File | Which analyses depend on it |
|---|---|---|---|
| 89 | SWE-bench harness requirements, architecture and version | api.md, scale.md, integration.md, dependencies.md | api.md D1.2 (one language, control container); scale.md D4.3 (disk); integration.md D6.2 option B, D6.4-A, spike S7, risk R6.3 |
| 90 | SWE-bench outcome classes, per-test report, cache by run id, fresh-container grading, fail-only parsers, hosted service | scale.md, integration.md | scale.md D4.3 cache table; integration.md D6.4 outcome mapping, options C and D; data.md `quality` block (`f2p_share`) |
| 91 | Dataset licence, issue dates, `difficulty` column, published results, other sets | data.md, integration.md | data.md D2.5 option B and the `contamination` label; integration.md D6.10 shortlist |
| 92 | Subscription token by `claude setup-token` and `CLAUDE_CODE_OAUTH_TOKEN`; macOS Keychain | api.md, ux.md, security.md | api.md D1.4 input list; ux.md D3.1 step 2; security.md D5.3-A and its fallback B; spike S2 |
| 93 | Which variables outrank the subscription token | api.md, security.md | api.md D1.5 (`admit` refusals); security.md D5.3 launch assertion; AC-10.1 coverage in audit.md |
| 94 | Fast mode off switch; speed vocabulary of a fast request | api.md, data.md, security.md, integration.md | api.md D1.5; data.md D2.3 validity rule and R2.5; integration.md D6.3 step 3; AC-4.2 coverage in audit.md |
| 95 | Transcript retention, `CLAUDE_CONFIG_DIR`, format stability | data.md, integration.md | data.md R2.1 (parser keyed by version); integration.md D6.3 (collection order), D6.6 (skill session's own configuration directory) |
| 96 | Usage-limit signal, message texts, usage query, budget flag | scale.md | scale.md D4.5 options A, B and C, R4.2; AC-2.3 clause (c) in audit.md |
| 97 | 1M default window; sub-agent model fallback | api.md | api.md D1.5 (context-key check, display-name grammar); C-T-8 and C-T-9 rows of integration.md D6.7 |
| 98 | Settings deny rule for web tools; proxy compatibility | security.md | security.md D5.6 and R5.8; D5.4 options B and C; spike S5 |
| 99 | GitHub token types, scoping, deletion and limits | security.md, scale.md, conflicts.md | security.md D5.2 options B, C and D, preflight probes, R5.1; scale.md D4.3 and R4.5; conflicts.md X1 and T12; spike S6; AC-1.3 clause (b) in audit.md |
| 100 | Docker socket, commit, pause, streams, networks | api.md, ux.md, security.md, conflicts.md | api.md D1.2 and D1.4 (options A and D), R1.3; ux.md D3.3 option C; security.md D5.1 and D5.4-B; conflicts.md T3 |
| 101 | Stock macOS tools; hosted macOS runners | api.md, integration.md | api.md D1.1 option D, D1.2 options C and D; integration.md D6.9; AC-1.4 coverage in audit.md |

### Cross-analysis contradictions

Compared: the nine files in scope against each other, and against the Claim Details of
`verification-elevation-gaps.md` (its row numbers are cited as "A-n").

1. **When `models.json` was edited (a real contradiction).**
   - api.md D1.5 option A: the file "was edited the day after it was tracked (`bf413de`)".
   - six_sigma_gaps.md, as verified in A-88: the tracked files were edited again the day they
     were first tracked.
   - **The code supports six_sigma_gaps.md.** Command:
     `TZ=UTC git log --no-walk --format='%h %aI %cd' --date=iso-local 90bdc3d bf413de` prints
     01:20:43Z and 01:27:58Z on 2026-11-29, seven minutes apart (row 12).

2. **Where request speed is visible (a real contradiction, now settled on the pinned version).**
   - elevation_assessment.md Candidate 2 Q2 (A-55, INACCURATE): speed "is visible only as an
     OpenTelemetry attribute".
   - data.md D2.3 and conflicts.md finding 2: the response records of a 2.1.322 transcript carry
     `message.usage.speed`.
   - **The transcript supports data.md and conflicts.md.** Command:
     `jq -c 'select(.message.usage.speed? != null)' $T | wc -l` prints 220, equal to the count of
     records with `message.usage`; the same filter with `== "standard"` also prints 220 (row 24).
     A-55 could confirm this only on a 2.1.221 fixture; this closes that limit for 2.1.322.
     Snapshot fact 15's "not confirmed for the 2.1.322 installed here" can be dropped. What stays
     unknown is the value a fast request carries (row 94).

3. **Whether the effort level is recorded per request (compatible; the newer finding supersedes).**
   - six_sigma_gaps.md (A-75, VERIFIED): a 2.1.221 transcript has no effort key in the
     per-request usage object.
   - data.md D2.3: request records carry `params.output_config.effort`.
   - Both hold: they name different objects and different versions. On 2.1.322 the effort level
     is per request, on the request record. Command:
     `jq -c 'select(.params.output_config.effort? != null)' $T | wc -l` prints 101, equal to the
     count of records with `params` (row 23). C-T-2's "taken from the request records" is
     therefore satisfiable from the transcript on the pinned version.

4. **Whether `instance_end` has been observed in this factory (both analyses are stale).**
   - elevation_assessment.md (A-56, VERIFIED at 02:20 with a count of 0) and data.md R2.2: never
     observed.
   - **The factory now holds one.** Command:
     `grep -c '"instance_end"' $F/.agentfactory/telemetry/steps/*.jsonl` prints 1 for
     `rootcause-all.jsonl` and 0 for the others; the record is dated 02:32:31Z (row 33). Snapshot
     fact 14 and section 6a are dynamic values and are out of date on this point.

5. **How many agents a bootstrap or `af up` leaves running (compatible, with a caveat).**
   - A-45: after bootstrap an image holds two provisioned agents (manager, supervisor) and an
     installed telemetry backend.
   - integration.md D6.2 and D6.7: L3 holds "an initialised factory with an empty vault and no
     records"; posture A runs "no manager, no supervisor"; posture C says `af up` starts both.
   - The code supports A-45 for what is provisioned and corrects posture C for what is started
     (row 79): `jq '.agents' $A/.agentfactory/startup.json` prints `["manager"]`. Posture A is
     consistent with both as long as `af up` is never run in a trial factory.

6. **Usage-limit strings (compatible, with a caveat for the detector).**
   - A-73: a shipped formula (`rapid-soldesign-plan`, L652-653 and L1183) already detects a limit
     by searching the pane for a "reached your … limit" or "usage limit" string.
   - scale.md D4.5: the detector uses "the documented limit messages" of snapshot 8b, which read
     "hit your … limit".
   - Not incompatible, but two vocabularies exist. Command:
     `grep -nE 'usage limit|reached your' $S/rapid-soldesign-plan.formula.toml` prints L652, L653
     and L1183. A detector built from snapshot 8b alone would miss the wording agentfactory's own
     formula looks for.

7. **Checked and found consistent** (same code, same reading):
   - The four input forms of `fable-implement` and which are MODE=issue: integration.md D6.5
     against A-9 and A-14 (`sed -n '146,150p'` on the formula).
   - `af install --init` at `quickstart.sh:1802-1803`: integration.md D6.2 against A-45.
   - The compare verb voiding on a model difference at `telemetry_compare.go:374`: api.md D1.3
     against A-17.
   - No verb empties the vault (`memory.go:103-208`): security.md D5.1 against A-6.
   - The skill's "only when asked" and its warning about running `claude`: integration.md D6.6
     (L209-212, L19-21) against A-109, A-33 and A-108.
   - `instance_start` and `instance_end` writers (`sling.go:835-862`, `done.go:706-720`): data.md
     D2.3 against A-12 and A-18.
   - The container's memory limit and `docker run` block (`quickdocker.sh:45`, `:601`): scale.md
     D4.1 against A-3.
   - Among the nine files in scope no two make incompatible claims about the same existing code.
     Where two of them cite the same fact (the Claude Code pin at `quickstart.sh:105`, the
     permission bypass at `session.go:757`, `paths.go:13-82`, the four existing profiles) the
     citations agree.
