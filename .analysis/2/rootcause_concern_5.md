# Concern #5 Investigation: every per-trial measurement in requirements 5.1–5.5 can be derived mechanically from what a trial produces

**Investigated by**: Sub-agent
**Date**: 2026-11-29

Scope: IMPLREADME §5.1–5.5 and §6.2; threats 2, 15 and 17; the Facts bullets on `af telemetry compare` and `/perfeval-agent`; seed-data note 10.
Sources: the open-source agentfactory at commit `54e6f11`, which is the same build as the installed `af v0.5.0-1-g54e6f11` (paths below are relative to that checkout and written `OSS:`). Also read: this dev factory's own step records and this session's own Claude Code transcripts, for field **names** only. Nothing under `pro-data/` was opened.

## Verdict: VALIDATED

## Summary

The assumption only partly holds. agentfactory writes one per-trial record locally: `.agentfactory/telemetry/steps/<agent>.jsonl`. It needs no OTLP endpoint. Threat 15 is accurate: recording is off until a gate file says `on`. But the record was built to diagnose formula steps, not to account for whole trials:

- Its token figures are per step and cover the main session only.
- They are empty for any step that spans a session recycle, and nothing is counted between steps.
- Its `model` field is the models.json **profile name**.
- Its `effort_level` is the **launch environment variable**, which threat 2 says must not be trusted.
- It has no field for requests, request speed, cost or busy time.

The Claude Code session transcripts fill most of these gaps: per-request model, effort, speed, exact thinking tokens, request ids and timestamps. Three conditions apply:

- the transcripts must be copied out per trial;
- the Claude Code version must be pinned, because these fields appear only in some versions (for example, `event.go:245-246` records that the exact thinking count is absent on older hosts);
- the design must write definitions that IMPLREADME does not give.

Two fields have **no mechanical source as written**:

1. **Busy time.** It is the primary speed metric of the decision rule (A, F.2, 7.4), but no field and no definition exists anywhere. A structural test on this session's own transcripts shows that two plausible definitions differ by more than 2×.
2. **List-price cost.** No transcript or record carries a cost. agentfactory's only price table is an unverified seed, keyed by profile name. It prices none of the Opus 5.5, Sonnet 5.5 or Fable 5.2 profiles under test, and it has no cache-read or cache-write rates.

Other sub-claims:

- The **no-formula row** ("Opus 5.5 `xhigh`, no formula") produces no step records at all. So 5.4, the formula digest and the `instance_*` times do not exist for it.
- **Not reproduced on OSS `54e6f11`:**
  - Facts says `compare` "judges output tokens only". In fact its metric is main output plus sub-agent *input + output*.
  - Facts says `compare` voids sets that "differ in model". In fact `model_constant` checks constancy *within* each arm only, so two arms with different models are not voided by it.
  - Seed note 10 says `report --json` "writes". No write path exists on the OSS `--json` path.

## 5-Whys Analysis

### Why #1: Why can a 5.x field not simply be read off what a trial produces today?

agentfactory writes only one per-trial artefact: the step log. Its schema is a closed allowlist, `StepEvent` at `OSS:internal/telemetry/event.go:141-380`. That allowlist has no field for:

- request count;
- request speed;
- list-price cost;
- busy time;
- the API model id;
- the request-level effort.

The field census of this factory's own `steps/*.jsonl` (Tests, row 3) confirms it. The event kinds are `instance_start`, `session_start`, `step_start`, `step_end` and `startup_end`, and no record carries any of those quantities.

Of the fields that do exist:

- `model` is decided by `resolveRecordModel`. It returns the `--model` flag value, the override marker, or `cfg.Agents[agent]` / `cfg.Default` from models.json (`OSS:internal/cmd/telemetry_record.go:113-131`). So it holds a **profile name**. The shipped price table says so explicitly: "af.model_profile and af.model both carry a profile name and never a model id" (`OSS:internal/cmd/install_telemetry_views/pricing.json:8`).
- `effort_level` on `session_start` and `step_end` is `launchEffortLevel()`, which is `os.Getenv("CLAUDE_CODE_EFFORT_LEVEL")` (`OSS:internal/cmd/prime.go:558-564`, `prime.go:125`, `done.go:233-236`). That is the profile's declared level. Threat 2 says the level actually used must come "from the request records, not from the profile".

### Why #2: Why are the token figures it does carry not trial totals?

They are derived once, at `af done`, from **one** transcript and **one** step window:

- **Main session only.** `attachGenerationScalars` (`OSS:internal/cmd/telemetry_generation.go:424-468`) reads the main session's transcript inside `[step_start.ts, step_end.ts)`. `event.go:227-232` says: "All three cover the MAIN agent only … a step that delegates reports less generation than it caused."
- **Empty across a recycle.** If the step spans a session recycle, the figures are left nil with `generation_unmeasured_reason=session_mismatch` (`telemetry_generation.go:438-441`). The same happens if the transcript is missing (`transcript_missing`, `telemetry_generation.go:110-116`).
- **Nothing between steps.** Spend between `step_end` and the next `step_start` has no step to land in. The bundled dashboard needs a separate "Spend outside steps" view for this (`OSS:USING_TELEMETRY.md:13`).
- **Sub-agent spend excludes cache.** `subagent_tokens` is per step and counts input + output, without cache (`OSS:internal/cmd/subagent_occupancy.go:50-54`; `OSS:internal/statusline/tokens.go:123`, `Spend() = InputTokens + OutputTokens`).
- **The exact thinking count is not on the report.** `af telemetry report --json` exposes `out_tokens`, `think_tokens_est`, `thinking_share`, `peak_ctx_tokens` and `subagent_tokens` per step row (`OSS:internal/cmd/telemetry_json.go:168-172`). It does not expose the exact `think_tokens`, `effort_level`, `host_version`, `formula_digest` or the `instance_*` records. A consumer must read the raw step log for those.

So adding up step records gives a lower bound on a trial's tokens, not its total.

### Why #3: Can the Claude Code transcripts fill those gaps?

Mostly yes, with conditions. A field-name census of this session's main transcript and its `subagents/agent-*.jsonl` (Tests, rows 4–6) shows these per-request fields:

- **On every `assistant` record:** `message.model`, `requestedModel`, `message.id`, `requestId`, `requestRef`, `timestamp`, `version`, `effort`, `perTurnEffort`, `message.usage.{input_tokens, output_tokens, cache_read_input_tokens, cache_creation_input_tokens, cache_creation.ephemeral_5m_input_tokens, cache_creation.ephemeral_1h_input_tokens, output_tokens_details.thinking_tokens, speed, service_tier, iterations[]}`.
- **On every `api-request` record:** `params.model`, `params.output_config.effort`, `params.thinking.{type, display}`, `querySource` and `timestamp`. `querySource` tells the main thread apart from a sub-agent.
- **Joins:** `assistant.requestRef` joins `api-request.id`. `message.id` maps 1:1 to `requestId`.
- **Thinking text:** thinking blocks carry a signature and mostly empty text. This session runs with `params.thinking.display` = `updates`, so some blocks carry short progress notes. Thinking can be **counted** from `thinking_tokens`, but cannot be measured from its text.
- **Not present anywhere:** a cost field.

The conditions:

1. **Version dependence.** These fields belong to the Claude Code version on this host. agentfactory itself records that the exact thinking count "is absent on 100% of usage blocks from claude 2.1.224" (`event.go:245-246`). Requirement 1.1 pins agentfactory only, not Claude Code.
2. **Retention.** Transcripts and sub-agent trees can be expired by the host (`event.go:302-303`; Facts: 30-day deletion).
3. **Definitions.** Transcripts give the raw material for "requests", "sub-agent tokens" and "busy time". IMPLREADME §5 names these quantities but does not define them.

### Why #4: Why are busy time and list-price cost not derivable even with transcripts?

**Busy time has no definition.**

- IMPLREADME uses it as the speed metric of the decision. It appears in A ("25% less busy time"), F.2 ("median paired saving in busy time") and 7.4 ("median busy time is below the current best's fastest trial").
- The only hint is the Facts phrase "busy generating 85–93% of the time".
- The seed-data table says the export has "busy time for 121 of" 610 runs. That itself shows busy time is a derivation over transcripts, not a stored field.
- agentfactory has no such quantity. `grep -rn busy OSS:internal` finds only unrelated uses.
- `perfeval.py time` attributes gaps between transcript entries to categories (`OSS:internal/cmd/install_skills/perfeval-agent/scripts/perfeval.py:777-815`), but defines no busy total.
- Definitions diverge sharply when sub-agents run in parallel. In this session, the request intervals `[api-request.timestamp, last assistant record of that requestRef]` cover **under half** of the main session's span, because the main session waits on sub-agents. Each sub-agent's intervals cover **over 90%** of its own span (Tests, row 5). "Main-session busy", "union across all transcripts" and "summed agent-minutes" are therefore different numbers for the same run.

**List-price cost has no price source the design can use.**

- No transcript carries a cost (Tests, row 4: no `costUSD` field).
- agentfactory says billed cost "lives in the backend (af telemetry usage)" (`OSS:USING_TELEMETRY.md:226`, `263-266`). That backend is the optional OTLP stack, which §6.2 does not store.
- The one local price table is `OSS:internal/cmd/install_telemetry_views/pricing.json`. The dev factory's copy is identical (Tests, row 7).
  - It is a seed: `"rates_verified": false`, "NOT verified at install time" (`pricing.json:4-5`, `:11`).
  - It is keyed by profile name (`:8`).
  - It lists only `default`, `opus-4-8`, `sonnet-5` and `gpt-4o` (`:16-36`), and leaves Fable out on purpose (`:12-15`).
  - It has only `input_per_mtok_usd` and `output_per_mtok_usd`, with no cache-read or cache-write rates. Yet cache tokens dominate an agent run's input, and the transcripts split cache writes by 5-minute and 1-hour TTL.
- Public list prices do exist, but the design has to supply them. The bundled Claude API reference (cached 2026-11-03; recalled from that reference, not fetched live) gives:
  - **Opus 5.5:** $4 input / $20 output, cache read $0.20.
  - **Sonnet 5.5:** $2 / $10, cache read $0.10.
  - **Fable 5.2:** $8 / $40, cache read $0.20.
  - **Cache writes:** 1.25× input (5-minute TTL), 2× input (1-hour TTL).
  - **Opus 5.5 fast mode:** $8 / $40.
  - Authoritative page: https://platform.claude.com/docs/en/about-claude/pricing
- The same reference documents `usage.output_tokens_details.thinking_tokens` and `response.usage.speed`. It also notes that tokens of server-side steps are itemised under `usage.iterations`.

### Why #5 (root cause): Why does the requirement assume derivation is free?

The requirements treat agentfactory's telemetry, plus `/perfeval-agent`'s inputs, as if they already were the per-trial measurement contract. That is the premise of threat 15 and §6.2. They are not:

- **What agentfactory's telemetry is for.** It is a per-step diagnostic: occupancy, generation of the main window, step timing. It keeps privacy by keeping only scalars (`OSS:internal/telemetry/doc.go:22-29`), leaves cost to an optional backend, and leaves model, speed and actual effort to the host.
- **What `/perfeval-agent` does.** It reconstructs the per-sub-agent and time views from transcripts itself (`OSS:internal/cmd/install_skills/perfeval-agent/SKILL.md:44`, `133-176`). It ranks "IE" (input-equivalent token weights, `SKILL.md:273`), not list-price dollars.
- **What is missing.** Nobody owns the per-trial accounting that 5.2, 5.3 and 5.5 ask for: trial bounds, a busy-time definition, request counting, a price table keyed by API model, and actual model, effort and speed. The pieces exist in two places (step log and transcripts). The derivation, its definitions and its version pinning do not.
- **The no-formula row.** It has no `instance_start` (`OSS:internal/cmd/sling.go:835-866` writes it only when a formula is instantiated), no step records and no formula digest. 5.4 and part of 5.5 simply do not exist for it.

## Per-field derivation map

| 5.x field | agentfactory step log (`steps/<agent>.jsonl`) | `af telemetry report --json` | Claude Code transcripts | Mechanical as written? |
|---|---|---|---|---|
| 5.1 pass/fail per test group | — | — | — | Yes, from grading the agent's diff (branch head against `base_commit`, recorded at `instance_end`, `OSS:internal/cmd/done.go:725`). This is a grader matter, not a telemetry one. |
| 5.2 wall-clock | `instance_start.ts` (sling, `sling.go:837`) to `instance_end.ts` (last `af done`, `done.go:708`) | no instance rows | first and last record `timestamp` | Partly. There is no `instance_end` when a run stalls, fails or is stopped at the cap, and no instance records at all for the no-formula row. The runner needs its own clock. |
| 5.2 busy time | — | — | `api-request.timestamp` plus assistant `timestamp` per `requestRef` | **No: undefined.** It becomes derivable only once the design defines it. |
| 5.2 time over the cap | — | — | — | Arithmetic on wall-clock and the item's cap. Needs a cap-enforcement policy (kill at the cap, or let it run). |
| 5.3 output tokens | `step_end.out_tokens`: main session only, per step, nil on recycle | `out_tokens` per row | `usage.output_tokens`, deduplicated per `message.id` (MAX, `event.go:212-215`) | Yes, from transcripts. Step records under-count. |
| 5.3 thinking tokens | `think_tokens` (host's count) and `think_tokens_est` (about 20% over, `event.go:217-221`) | estimate only | `usage.output_tokens_details.thinking_tokens` | Yes, on this host version. Absent on older hosts. |
| 5.3 sub-agent tokens | `subagent_tokens` (input + output, no cache), `subagent_in/out_tokens`, per step | `subagent_tokens` | `<session>/subagents/**/agent-*.jsonl` plus `.meta.json` | Yes, but **which quantity** is undefined. Threat 9's "65% of output" implies output. |
| 5.3 requests | — | — | distinct `message.id` / `requestId`, and `api-request` records | Yes, but the count rule is undefined. One `api-request` had no response here (in flight), so "requests sent" and "responses" differ. |
| 5.3 list-price cost | — | — ("billed cost lives in the backend") | no cost field | **No.** Needs a committed price table keyed by API model with five rates. |
| 5.4 per formula step | `step_start` / `step_end` pairs | one row per step | — | Yes, with holes for INTERRUPTED and session-mismatch steps. Not applicable to the no-formula row. |
| 5.4 per sub-agent | totals per step only | — | sub-agent tree, `querySource` | Yes, via `perfeval.py tokens --detail` over the transcripts. |
| 5.4 per child agent | the child's own step log | `--agent <child>` | — | Yes, but `fable-implement` has none: `grep "sling --agent"` over `OSS:internal/cmd/install_formulas/fable-implement.formula.toml` is empty. |
| 5.5 item, trial number, configuration | `sling_digest` can attest an input digest (`event.go:368-379`) | — | — | Not produced by the trial. The runner must stamp them. |
| 5.5 agent | `agent` | `agent` | project-directory slug | Yes. |
| 5.5 formula digest | `formula_digest` on `instance_start` and `instance_end` (sha256 of the raw file, `sling.go:841-849`, `done.go:711-720`) | — | — | Yes. Absent for the no-formula row. |
| 5.5 agentfactory version | `af_version` / `af_commit` on `instance_start` and `session_start` | — | — | Yes, if built with ldflags. Otherwise they read "dev" / "unknown" (`event.go:351-354`). |
| 5.5 Claude Code version | `step_end.host_version` | — | `version` on every record | Yes. |
| 5.5 model | `model` = **profile name** (or a raw `--model` value) | `model` (profile) | `message.model`, `requestedModel`, `api-request.params.model` | Only from transcripts. |
| 5.5 thinking level | `effort_level` = launch env `CLAUDE_CODE_EFFORT_LEVEL` | — | `api-request.params.output_config.effort`; assistant `effort` / `perTurnEffort` | Only from transcripts. The agentfactory field is the profile value that threat 2 forbids relying on. |
| 5.5 request speed as reported | — | — | `message.usage.speed` | Only from transcripts. |
| 5.5 start and end time | `instance_start.ts` / `instance_end.ts` | `started` per row | timestamps | Yes, with the same caveats as wall-clock. |

## Sub-claims named in the concern

### Threat 15 holds

- **Off by default.** The gate is the file `.agentfactory/.telemetry-gate`. Absent means off, and `af install --init` never seeds it (`OSS:internal/cmd/telemetry.go:86-98`; `OSS:USING_TELEMETRY.md:61-64`).
- **Gate read per command.** `af sling`, `af prime` and `af done` each read the gate when they run (`sling.go:151`, `prime.go:62`, `done.go:100`). So it must say `on` **before** the first `af sling`, or the trial has no `instance_start`.
- **How to enable.** `af telemetry on`, or `"telemetry": "on"` in `startup.json`, which a bare `af up` applies (`USING_TELEMETRY.md:63-64`).
- **No endpoint needed.** With no `telemetry.json`, `LoadTelemetryConfig` returns an empty config (`OSS:internal/config/telemetry.go:55-61`). Export then returns early (`telemetry_record.go:300-302`), and records are still appended locally (`OSS:internal/telemetry/store.go:115-141`). `af telemetry on` says this itself (`telemetry.go:186-187`).
- **`/perfeval-agent` stops without it.** Its instruction is "Stop and say so if telemetry is off" (`SKILL.md:48`).
- **Read-only status here.** The gate file reads `on` in this dev factory, and `startup.json` has `"telemetry": "on"`.
- **Rotation without a backend.** The export cursor never advances, so rotation is refused until the 40 MB hard cap. Then the kept generation is dropped and counted as lost (`store.go:35-36`, `175-193`, `226-228`). The store must slice each trial out by `instance_id` and copy it at trial end.

### Threat 17: the list exists, but `compare` cannot enforce it across arms

- **The list.** `OSS:internal/cmd/telemetry_compare.go:42-57` defines `af_commit_constant`, `host_version_constant`, `formula_digest_constant`, `checkout_commit_constant`, `input_digest_constant` and `steps_closed_constant`, plus `model_constant` and seven more checks. So threat 17's list is accurate as a list.
- **Within-arm only.** `compareConstantCheck` fails only when a value varies **within one arm** (`telemetry_compare.go:523-540`). The test that pins it is named "every arm-constancy check names itself", and it mutates one run inside one arm (`telemetry_compare_test.go:474-520`).
- **Cross-arm only on surface B.** `formula_digest` and `steps_closed` are compared across arms only on surface B (`telemetry_compare.go:475-492`, `619-649`).
- **Consequence.** "Equal across both sets" is not what the tool checks. The project must apply the list itself, across every trial in a comparison, with the model as the one field allowed to differ. It reads the fields from the step log.
- **No input digest without the flag.** `sling_digest` is absent unless the runner passes `af sling --input-digest`. Every `instance_start` in this factory lacks it (Tests, row 3).

### Facts bullet on `compare`: partly not reproduced

- **Metric.** It is `Σ over closed steps of out_tokens + subagent_tokens` (`OSS:internal/telemetry/protocol.go:74-75`, `:219`; `OSS:USING_TOKENOMICS.md:177`). `subagent_tokens` is sub-agent input + output, so "output tokens only" is inexact.
- **Model.** Two arms that each hold one model, but different ones, pass `model_constant`.
- **Still true:** `compare` cannot answer the question. Its metric is tokens, with no quality or wall-clock; its arms are fixed at 5 runs (`OSS:internal/tokenomics/protocol.go:36-38`); and `measured_steps_cover_closed` voids any run with an unmeasured step (`telemetry_compare.go:494-505`).

### Seed note 10: not reproduced on OSS `54e6f11`

- **No write path.** `af telemetry report --json` dispatches to `emitTelemetryReportJSON` (`telemetry.go:159-165`). That calls `telemetryReportDTO` (`telemetry_json.go:295-339`, `498-507`). It only reads: `ReadEvents` (`store.go:277-320`, read-only), the recovery log and `startup.json` (`telemetry_context_read.go:55-61`). It prints to stdout.
- **`--export` is ignored with `--json`.** The JSON branch returns before the switch that honours `--export` (`telemetry.go:159-165` against `:196-197`, `:225-231`). Cursor writes happen only through `--export`, `af done` and rotation.
- **`af telemetry startup` does write.** It is a different verb (`telemetry.go:63-67`).
- **Possible build difference.** The production build may differ. That was not checked; seed note 2 puts such differences out of scope.
- **Implication.** Inside the eval container, capturing `report --json` per trial is side-effect free on this build. The command was **not executed** here, per the hard rules; this rests on code reading.

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| The step record is a closed scalar allowlist, schema v1 | `OSS:internal/telemetry/event.go:6`, `:141-380` | `const SchemaVersion = 1`; `type StepEvent struct {…}` has no request, cost, speed or busy field |
| `model` is the profile name | `OSS:internal/cmd/telemetry_record.go:113-131` | `if name := cfg.Agents[agent]; name != "" { return name, telemetry.ModelSourceModelsJSON }` |
| `effort_level` is the launch env value | `OSS:internal/cmd/prime.go:558-564`; `done.go:233-236` | `level := os.Getenv(config.EnvEffortLevel)`; "echoed from the launch env rather than re-derived" |
| Generation figures cover the main session, one window, nil across a recycle | `OSS:internal/cmd/telemetry_generation.go:424-468`; `event.go:227-236` | `if span.sessionID == "" \|\| … span.sessionID != ev.SessionID { … ReasonSessionMismatch` |
| Thinking text is not countable; the exact count is version-gated | `event.go:217-221`, `:241-253`; `telemetry_generation.go:250-256`, `:294-300` | "thinking text is not written to the transcript"; "absent on 100% of usage blocks from claude 2.1.224" |
| Sub-agent figure is spend, not output | `OSS:internal/cmd/subagent_occupancy.go:50-54`; `OSS:internal/statusline/tokens.go:123` | `func (m MessageUsage) Spend() int64 { return m.InputTokens + m.OutputTokens }` |
| Sub-agent transcript location | `subagent_occupancy.go:40-46`, `:110-120` | `filepath.Join(filepath.Dir(transcript), sessionID, "subagents")`, walked recursively for `agent-*.jsonl` |
| Report JSON rows lack exact thinking, effort, host and digest fields | `OSS:internal/cmd/telemetry_json.go:102-180` | Row fields stop at `out_tokens`, `think_tokens_est`, `thinking_share`, `peak_ctx_tokens`, `subagent_tokens`, `repeat_reads`, `sessions` |
| Cost is not local | `OSS:USING_TELEMETRY.md:226`, `:263-266`, `:313` | "billed cost lives in the backend (af telemetry usage)" |
| Price table is an unverified, profile-keyed seed without the models under test or cache rates | `OSS:internal/cmd/install_telemetry_views/pricing.json:4-5`, `:8`, `:16-36` | `"rates_verified": false`; models `default`, `opus-4-8`, `sonnet-5`, `gpt-4o`; only `input_per_mtok_usd` / `output_per_mtok_usd` |
| Telemetry is off by default; no endpoint needed for local records | `OSS:internal/cmd/telemetry.go:86-98`, `:186-187`; `OSS:internal/config/telemetry.go:55-61`; `telemetry_record.go:300-302` | "Absent ⇒ off … NEVER seeded by af install --init"; "step timing will be recorded locally" |
| `instance_start` and `instance_end` carry digest, af build, checkout and base commit | `OSS:internal/cmd/sling.go:835-866`; `done.go:707-724` | `ev.FormulaDigest, _ = formulaSHA256(formulaPath)`; `ev.AFVersion, ev.AFCommit = Version, Commit`; `ev.BaseCommit = baseCommit(cwd)` |
| `compare` constancy is per arm | `OSS:internal/cmd/telemetry_compare.go:523-540`; `telemetry_compare_test.go:474` | `for _, arm := range arms { seen := …; if len(seen) > 1 { check.Passed = false` |
| `compare` metric | `OSS:internal/telemetry/protocol.go:74-75`, `:219` | `m.Metric = out.total + subagent.total` |
| `report --json` reads only | `telemetry.go:159-165`; `telemetry_json.go:295-339`, `:498-507`; `store.go:277-320` | `return emitTelemetryReportJSON(cmd, factoryRoot)` then `fmt.Println(string(data))`; no write call on the path |
| `/perfeval-agent` needs telemetry, the report JSON and transcripts; ranks IE, not dollars | `OSS:internal/cmd/install_skills/perfeval-agent/SKILL.md:43-48`, `:273-276` | "Stop and say so if telemetry is off"; "IE (input equivalent) = input + 0.1 × cache_read + 1.25 × cache_create + 5 × output". The dev copy is byte-identical. |
| `perfeval time` has categories but no busy total | `…/perfeval-agent/scripts/perfeval.py:777-815` | "the gap BEFORE it is charged to category" |
| `fable-implement` slings no child agent | `OSS:internal/cmd/install_formulas/fable-implement.formula.toml` | `grep -n "sling --agent\|af sling"`: no matches; 32 `[[steps]]` |
| Public price and field documentation | bundled Claude API reference (cached 2026-11-03; not fetched live); https://platform.claude.com/docs/en/about-claude/pricing | Opus 5.5 $4 / $20, cache read $0.20; Sonnet 5.5 $2 / $10, $0.10; Fable 5.2 $8 / $40, $0.20; cache write 1.25× (5 min) / 2× (1 h); `response.usage.speed`; `usage.output_tokens_details.thinking_tokens`; sum `usage.iterations` |
| Transcripts carry account identity fields (relevant to §6.1, not copied) | field census, Tests row 4 | field names `accountUuid`, `organizationUuid`, `attachment.context.userEmail` present |

## Tests Performed

| # | Test | Command | Result |
|---|---|---|---|
| 1 | Confirm `af telemetry` verbs and read-only forms | `af telemetry --help`; `af --version` | PASS. `on\|off\|status\|report\|band\|usage\|compare\|rebuild\|startup`. "usage is the one verb that needs a reachable endpoint". Build `v0.5.0-1-g54e6f11`. |
| 2 | Read the gate without toggling it | `cat …/.agentfactory/.telemetry-gate`; read the `telemetry` key in `startup.json`; key names of `telemetry.json` | Gate `on`; `startup.json` telemetry `on`; `telemetry.json` keys are `endpoint, export_timeout_ms, headers, otlp_http_path_traces, protocol, resource_attributes_extra` (values not printed). |
| 3 | Field census of this dev factory's step logs (names and closed vocabularies only) | `python3 -I <scratch>/c5/scripts/stepkeys.py …/telemetry/steps/*.jsonl` | `instance_start`: `af_commit, af_version, checkout_commit, formula_digest, model, model_source, tokenomics_state, …`, with no `sling_digest`. `step_end`: `out_tokens, think_tokens, think_tokens_est, in_tokens, cache_*_tokens, subagent_* (only where delegated), host_version, effort_level, duration_ms, …`. No `instance_end` yet (no completed run). No request, cost or speed field on any kind. `model_source` is always `models_json`. |
| 4 | Field census of this session's transcripts (names only) | `python3 -I <scratch>/c5/scripts/keys.py` and `probe.py` over the main JSONL and `subagents/agent-*.jsonl` | PASS for presence on **every** assistant record (main and sub-agents): `message.model, requestedModel, requestId, requestRef, effort, perTurnEffort, version, timestamp, usage.speed, usage.iterations, usage.output_tokens_details.thinking_tokens`. `api-request` records carry `params.model, params.output_config.effort, params.thinking`. Thinking blocks are signed and mostly empty. No cost field. |
| 5 | Can requests be joined and busy intervals formed? | `python3 -I <scratch>/c5/scripts/reqjoin.py …` | PASS. `requestRef` joins `api-request.id` for every response; `message.id` maps 1:1 to `requestId`; one `api-request` per file has no response (in flight). Request intervals cover **under half** of the main session's span but **over 90%** of each sub-agent's, so the busy-time definition changes the figure by more than 2×. |
| 6 | Closed-vocabulary request fields | `python3 -I <scratch>/c5/scripts/vocab.py …` | `params.thinking.type` is `adaptive` and `display` is `updates`. `usage.speed` reads `standard` throughout. `querySource` separates the main thread from sub-agents. `requestedModel == message.model` on every record. `usage.iterations` has one entry of type `message` per response. |
| 7 | Does the shipped price table cover the profiles under test? | `diff` of OSS `pricing.json` against the dev copy; compare its keys with the dev `models.json` profile names | Identical. It prices **none** of the Opus 5.5, Sonnet 5.5 or Fable 5.x profiles. It has input and output rates only. |
| 8 | Child agents of `fable-implement` | `grep -n "sling --agent\|af sling" …/fable-implement.formula.toml` | No matches: no child agents. |
| 9 | Run the OSS telemetry tests offline | `GOCACHE/GOTMPDIR/TMPDIR=<scratch>/c5 GOPROXY=off go test ./internal/telemetry/` | NOT RUN. The scratch filesystem refuses to execute the test binary (`permission denied`). The test was not retried outside the scratch area, per the hard rules. Findings rest on code reading and rows 3–7. |
| 10 | `af telemetry report --json` side effects | none (forbidden by the hard rules) | Code reading only; see the seed-note-10 section above. |

## Conclusion

**VALIDATED.** The per-trial measurements are not all derivable mechanically from what a trial produces as the requirements are written.

**Sub-claims that hold:**

- Threat 15 (telemetry off by default; step records local and endpoint-free; `/perfeval-agent` stops without them).
- The 5.4 per-step and per-sub-agent breakdown, given copied transcripts.
- Output and thinking tokens, Claude Code version, agentfactory version, formula digest and start/end time, given a pinned Claude Code version and copied transcripts.
- Model, thinking level actually used, and request speed — but **only** from transcripts, never from agentfactory's profile-derived fields.

**Sub-claims that do not hold:**

- Busy time: no definition and no source.
- List-price cost: no usable price source.
- Requests and sub-agent tokens: sources exist but the quantities are undefined.
- Every 5.x field for the no-formula row: there are no step records.
- Trial totals from step records: they are lower bounds.
- Facts' description of `compare` (metric and model voiding) and seed note 10's premise: not reproduced on OSS `54e6f11`.

**What the design must do:**

1. **Enable recording in the container image before the first `af sling` of a cycle.** Write `on` to `.agentfactory/.telemetry-gate`, or set `startup.json` `"telemetry": "on"` and run `af up`. No `telemetry.json` or backend is needed. Before every trial, assert the gate is on; after it, assert an `instance_start` exists for the trial.
2. **Own a versioned trial-measurement derivation.** It reads three inputs, each copied out at trial end:
   - the trial's slice of `steps/<agent>.jsonl`, selected by `instance_id`;
   - `af telemetry report --agent <agent> --json` (read-only on this build);
   - every transcript of the trial's worktree project directory: main session, `subagents/**/agent-*.jsonl` and `.meta.json`.

   Trial totals come from the transcripts, deduplicated per `message.id` with MAX and summing `usage.iterations`. The per-step breakdown comes from the step log.
3. **Write the definitions IMPLREADME leaves open**, into the result schema:
   - **Busy time:** recommended as the union, across main and sub-agent transcripts, of request intervals `[api-request.timestamp, last assistant record with that requestRef]`, inside the trial window. Main-session busy time and agent-minutes are reported beside it, so the 25% bar is judged on a named quantity.
   - **Requests:** responses carrying usage, counted separately from requests that got no response.
   - **Sub-agent tokens:** sub-agent output tokens, with spend reported separately.
   - **Thinking tokens:** the host's count, `null` when absent, never silently the estimate.
   - **Time over the cap:** defined together with the cap-enforcement rule.
4. **Commit a price table.** Key it by API model id (`claude-opus-5-5`, `claude-sonnet-5-5`, `claude-fable-5-2`, …). Give each model five rates: input, output, cache write 5 min, cache write 1 h, cache read. Record the source URL and the date. Compute list-price cost per request from the transcript's usage split; an unpriced model gives `null`. Do not use agentfactory's `pricing.json`.
5. **Take model, thinking level and speed per request from the transcripts.** Mark a trial invalid when any request reports `usage.speed` other than standard (4.2), an effort other than the configuration's (threat 2), or an unexpected model.
6. **Pin the Claude Code version in the container**, not only agentfactory. Keep a parser fixture per pinned version, and fail loudly when expected fields (`api-request` records, `thinking_tokens`, `speed`) are missing.
7. **Have the runner stamp identity and its own clock.** It records the item id, trial number, configuration and its own start and end times. That clock is the only source for the no-formula row and for runs that never reach `instance_end`. The runner also passes `--input-digest` with the item's digest. For the bare-model row, 5.4 and the formula digest are defined as not applicable.
8. **Implement the threat-17 hold-constant check in project code, across all trials of a comparison.** Do not delegate it to `af telemetry compare`: that checks constancy only within each arm and uses five-run arms.
9. **Tell the requirements owner:** the Facts wording on `compare` and the premise of seed note 10 do not match OSS `54e6f11`. IMPLREADME was not modified.
