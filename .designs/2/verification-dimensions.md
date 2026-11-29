# Fidelity Verification Report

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

## Summary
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

## Claim Details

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

## External-documentation claims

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

## Cross-analysis contradictions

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
