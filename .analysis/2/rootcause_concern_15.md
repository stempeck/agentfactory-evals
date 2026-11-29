# Concern #15 Investigation: A cheaper profile can plausibly clear the 25% busy-time bar, given where the time goes

**Investigated by**: Sub-agent
**Date**: 2026-11-29

## Verdict: VALIDATED

## Summary

The requirements set a 25% busy-time bar (IMPLREADME.md:266) and name Opus 5.5 `medium` as the first candidate (IMPLREADME.md:268). Their own speed model only lets thinking tokens shrink ("about 15% fewer tokens if nothing else changes", IMPLREADME.md:525-528). Under that model, `medium` cannot be predicted to clear the bar. Removing every thinking token at `high` (36.4% of output) saves at most 31-34% of busy time. Clearing 25% needs 74-81% of `high`'s thinking to disappear, which means `medium` would have to run at a thinking share of 10-13%. Repeating the `xhigh`→`high` step one level down saves only about 10-11%.

The bar is plausibly reachable only through an effect the requirements never quantify: lower effort also shortens non-thinking output and cuts the number of tool calls. Public Anthropic documentation (checked) says effort acts on all output tokens and on tool-call count. Anthropic's published Opus 5.5 agentic-coding figures put `medium` at about 72% of `high`'s cost per task. Translated to busy time, that is about 23-26%, right at the bar and not established for this formula.

Three things in the design can shift the result by more than that margin:
- **Tool-bound test time.** The formula runs the full suite three times unconditionally, and effort does not touch that time.
- **Retry loops.** Lower effort can trigger the formula's retry and iteration loops, which add time.
- **Each item's test-suite duration.** A slow suite shrinks the share of busy time that tokens drive.

The records do not contain a basis for predicting `medium`. The requirements' stated figures for thinking share, the sub-agent share, 105 tok/s and the 85-93% generating share reproduce. "Sonnet 5.5 streams about 15% faster" does not. Last, if `medium` holds quality but saves less than 25%, none of the three verdicts (IMPLREADME.md:30-37) applies.

Mixed sub-claims: the concern holds as a risk. Verdict 1 is plausibly reachable, but not predictable from the requirements' own numbers. The design must write a prediction that rests explicitly on a reduction in non-thinking output, and must control item test-suite time.

## 5-Whys Analysis

### Why #1: Why might the first candidate (`medium` on Opus 5.5) fail to clear the 25% bar?

Because the only speed mechanism the requirements quantify is fewer thinking tokens, and that mechanism is too small on its own.
- IMPLREADME.md:43-45: "A thinking-level change is worth tens of percent at best: thinking is 36–46% of the output tokens, and run time follows output tokens."
- IMPLREADME.md:525-528 (threat 10): "Thinking is 45.6% of Opus 5.5 output at `xhigh` and 36.4% at `high`, about 15% fewer tokens if nothing else changes. … Either alone is under the 25% bar."
- IMPLREADME.md:51-53: "A run is busy generating 85–93% of the time, so run time follows output tokens."

The arithmetic below comes from `arith.py`, using IMPLREADME figures only. g is the share of busy time spent generating, and s_h = 0.364 is the thinking share at `high`.

| Quantity | g = 0.85 | g = 0.93 |
|---|---|---|
| Ceiling if **all** thinking at `high` vanished (s_h × g) | 30.9% | 33.9% |
| Share of `high`'s thinking that must vanish to reach 25% (0.25 ÷ (s_h × g)) | 80.8% | 73.9% |
| Output-token cut needed (0.25 ÷ g) | 29.4% | 26.9% |
| Maximum thinking share at `medium` that still clears 25% | 9.9% | 13.0% |
| Busy saving if `high`→`medium` repeats the `xhigh`→`high` step (thinking per visible token −31.7%, total output −11.5%) | 9.8% | 10.7% |

The same model reproduces the requirement's own `xhigh`→`high` figure: total output per visible token falls 14.5%, which is the "about 15%". That step is worth 12.3-13.5% of busy time.

So under the requirements' own model, `medium` would need to almost stop thinking, at less than a third of `high`'s thinking share, to clear the bar.

### Why #2: Why is the requirements' model so restrictive?

It holds everything except thinking constant ("if nothing else changes"). It also treats 85-93% of busy time as proportional to output tokens and the rest as fixed. Two refinements make the ceiling lower still:

- **First-token wait.** The 105 tok/s figure reproduces only when the rate is output tokens divided by whole-request time, first-token wait included. It does not reproduce on streaming time alone. If a share q of in-flight time is first-token wait that does not scale with output, the ceiling becomes s_h × g × (1 − q). For q = 0.1 / 0.2 / 0.3 the all-thinking ceiling falls to 27.8-30.5% / 24.8-27.1% / 21.7-23.7% (`arith2.py`).
  - Caveat [Inferred]: Opus 5.5 streams thinking blocks with empty text by default ("omitted"). Much of the first-token wait may therefore be thinking itself, which would scale with output, so q may be near 0. Which case holds is not established. The design must measure it, not assume it.
- **Tool-bound time.** The non-generating 7-15% (the test suite, git, `gh`, waiting on tools) does not move with effort (see Why #4).

### Why #3: Why could `medium` still clear the bar? (the sub-claim that does not hold as a blocker)

Effort is not a thinking-only knob. Checked on 2026-11-29 at https://platform.claude.com/docs/en/build-with-claude/effort:

> "The effort parameter affects **all tokens** in the response, including: Text responses and explanations; Tool calls and function arguments; Thinking (when active) … Lower effort also means fewer and terser tool calls."

From the same page's "Effort with tool use" section, lower effort tends to "Combine multiple operations into fewer tool calls; Make fewer tool calls; Proceed directly to action without preamble; Use terse confirmation messages."

Fewer tool calls also means fewer requests, so fewer first-token waits and fewer tool round-trips. That reduces non-generating time too.

Published Opus 5.5 figures, checked through a WebFetch summary of https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence (SWE-bench Pro subset):

| Effort | Pass rate | Cost per task |
|---|---|---|
| `low` | 87.4% | $0.11 |
| `medium` | 92.8% | $0.21 |
| `high` | 95.3% | $0.29 |
| `xhigh` | 96.7% | $0.74 |

The page says: "Measured against `high`, Claude Opus 5.5 scored about 2.5 points lower at its default, `medium`, for about 70% of the cost per task." It also says: "On long coding tasks, `medium` cost about 30% to 52% less than `high`" (the excerpt read does not name the model) and "Lower effort costs less and is often faster." It gives no Opus 5.5 per-level token counts and no coding wall-clock times.

If output tokens fall about as much as cost does, $0.21 / $0.29 = 0.724, a 27.6% cut. That gives a busy saving of 23.4% at g = 0.85 and 25.7% at g = 0.93, which straddles the bar. A 30% cut gives 25.5-27.9%, and 52% gives 44-48% (`arith2.py`). Combining the thinking step with a cut in non-thinking output, the visible (non-thinking) output must also fall 17-20% (`arith.py` section (b)).

Counter-evidence, also checked on the effort page: for Claude Opus 5, "changing effort does not reliably shorten responses". For Fable 5.2, "Effort barely changes how long the model's replies are". The page makes no such statement for Opus 5.5.

So it is plausible, and the public data puts the expected saving within a few points of the bar, on a harness that is not this formula.

### Why #4: Why can't the project know in advance whether it clears?

There are three reasons.

**(a) No basis in the records.** The records do not contain a basis for predicting `medium` for `fable-implement` on Opus 5.5. IMPLREADME.md:58-60 already says: "The effect of the thinking level on speed and on quality is not established." IMPLREADME.md:585 lists "Whether a lower thinking level costs quality" as not known.

**(b) The formula fixes steps that effort cannot remove.** It has 32 `[[steps]]` and states "No proportionality knob" (fable-implement.formula.toml:20). The time inside those steps splits into two kinds.

- **Token-bound time, which shrinks with effort.**
  - Four parallel investigators: `:525` "Spawn 4 investigators **in a single message**" and `:582` "ALWAYS all 4 in parallel". The 18-minute step in threat 11 is gated by the slowest of the four.
  - The blind-reviewer sub-agent (`:857`, `:867`), which is the 7-minute step.
  - Writing the pinning tests.

  Sub-agents produce about 65% of output (IMPLREADME.md:522; reproduced). Per Claude Code's docs (checked, https://code.claude.com/docs/en/model-config), "If `CLAUDE_CODE_EFFORT_LEVEL` is set, that level applies instead" for subagents. That is the variable an `af` profile sets (`internal/config/models.go:96` `const EnvEffortLevel = "CLAUDE_CODE_EFFORT_LEVEL"`). So a `medium` profile should reach the sub-agents as well. This is [Inferred] from the docs; confirm it from request records per threat 2.

- **Tool-bound time, which effort does not touch.** The formula text prescribes three unconditional full-suite runs:
  - `preflight-tests` on main (`:288-290`)
  - Phase 7 `<TEST_CMD> 2>&1 | tee …test_results.txt` (`:801`), "Re-run and re-save … until the suite is green" (`:814`)
  - `run-tests` (`:1072-1075`)

  There is also a conditional fourth run on main (`:1087-1091`), plus targeted runs in Phase 5 (`:707`) and after each Phase 6 edit (`:750`). Threat 11 (IMPLREADME.md:529-531) says the suite runs twice in the median run; that observation was not checked here against the formula's three.

**(c) Retry loops can add time at lower effort** [Inferred]. Several gates loop:
- consensus failure spawns two more investigators (`:571`);
- GREEN retries up to 3 times (`:753-757`);
- blind review below 8/10 iterates up to 3 times (`:47`, gate-8).

A lower-effort run that fails one more gate pays for extra steps. That can cancel the saving on the items concerned. The Sonnet 5.5 guidance (bundled claude-api skill reference, cached 2026-11-03) says that "at `low` … the model is more likely … to skip verifying a change". The effect at `medium` on Opus 5.5 is unknown.

### Why #5: Why does this matter for choosing rows and writing the prediction?

The bar sits inside the uncertainty band. Item choice and formula structure move the result by more than the margin:

- **Test-suite duration dilutes the saving** (`arith2.py`, 31-minute small item, g = 0.9 on the source repository; the 31 minutes is from IMPLREADME.md:293). Public items may come from repositories with slower suites (IMPLREADME.md:132-137, 406-408).

  | Suite duration | g becomes | Saving at a 30% output cut | Output cut needed for 25% |
  |---|---|---|---|
  | ~1 min ×3 | 0.90 | 27.0% | 27.8% |
  | 3 min ×3 | 0.75 | 22.6% | 33.2% |
  | 5 min ×3 | 0.65 | 19.5% | 38.5% |
  | 10 min ×3 | 0.48 | 14.4% | 52.0% |

  A speed item drawn from a repository with a multi-minute suite cannot clear 25% on any plausible token cut.
- **The noise condition raises the effective bar.** F.2 also requires the saving to be "larger than the largest baseline-against-baseline difference" (IMPLREADME.md:385-387). Threat 7 allows ±50% duration from provider load (IMPLREADME.md:514-515).
- **The verdict set has a gap.** If `medium` holds quality but saves, say, 15%, verdict 1 fails on speed. Verdict 2 fails because a cheaper profile held quality, and verdict 3 is about the formula. The table then "supports" none of the three, which breaks the success definition at IMPLREADME.md:30-37.
  - The row rule "step down … until quality breaks" (IMPLREADME.md:39-41) would then add `low`, which is not in the planned table (IMPLREADME.md:22-28).
  - By the arithmetic, `low` is the thinking-level row most likely to clear 25%: public Opus 5.5 cost is about a third of `high`, at about 8 points lower on the SWE-bench Pro subset.

**Root cause:** The requirements set a 25% busy-time bar and choose `medium` as the first candidate. Their only quantified speed model, thinking tokens alone, predicts `medium` cannot clear it. Clearing depends on two things the requirements neither quantify, predict nor control:
- how much lower effort shortens non-thinking output and cuts tool calls (public data puts the result at about 23-26%, right at the bar);
- the tool-bound share of each item's busy time.

The success definition also lacks an outcome for "quality held, saving under 25%".

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| The bar and the first candidate | IMPLREADME.md:266, 268 | "25% less busy time"; "the next lower thinking level on the same model (`medium` on Opus 5.5)" |
| The requirements' thinking-only model | IMPLREADME.md:43-45, 525-528 | "thinking is 36–46% of the output tokens"; "about 15% fewer tokens if nothing else changes … Either alone is under the 25% bar" |
| Run time follows output tokens; 85-93% generating | IMPLREADME.md:51-53 | "about 105 output tokens per second … busy generating 85–93% of the time" |
| Speed effect not established | IMPLREADME.md:58-60 | "The effect of the thinking level on speed and on quality is not established" |
| Fixed floor | IMPLREADME.md:61, 122-123, 293-295 | "30 minutes on a 20-line change"; "floor is 22 to 25 minutes"; median 31 min for ≤60 lines |
| Where the time goes | IMPLREADME.md:529-531 | "parallel investigation step takes 18 minutes, blind review 7, the pinning tests 5, and the project's test suite runs twice" |
| Three verdicts only | IMPLREADME.md:30-37 | no outcome for "holds quality, <25% faster" |
| Row rule | IMPLREADME.md:39-41 | "step down one factor at a time … until quality breaks"; the table at :22-28 has no `low` row |
| F.2 noise condition | IMPLREADME.md:385-387 | "at least 25% and larger than the largest baseline-against-baseline difference" |
| No proportionality | fable-implement.formula.toml:20 | "**No proportionality knob.** There is no complexity classification" |
| Four parallel investigators | fable-implement.formula.toml:525, 582 | "Spawn 4 investigators **in a single message**"; "ALWAYS all 4 in parallel" |
| Consensus retry adds investigators | fable-implement.formula.toml:571 | "First failure -> spawn 2 more investigators" |
| Full test suite, three unconditional runs | fable-implement.formula.toml:288-290, 801, 1072-1075 | preflight on `origin/{{default_branch}}`; Phase 7 `<TEST_CMD> 2>&1 \| tee …`; "Run the full test suite" |
| Suite re-run until green; conditional run on main | fable-implement.formula.toml:814, 1087-1091 | "Re-run and re-save `test_results.txt` until the suite is green"; "Check if failure exists on main" |
| Blind reviewer sub-agent; iteration ×3 | fable-implement.formula.toml:857, 867, 47 | "A fresh sub-agent sees ONLY…"; "Blind review < 8 three times → Escalate" |
| Profile carries effort via env | agentfactory-oss internal/config/models.go:96 | `const EnvEffortLevel = "CLAUDE_CODE_EFFORT_LEVEL"` |
| Profiles for the rows exist in the dev factory | .agentfactory/models.json:94-103, 112-115, 130 | `opus-5-5-high` → `high`; `opus-5-5-medium` → `medium`; `sonnet-5-5-high` → `high`; `"fable-implement": "opus-5-5-high"` |
| Effort acts on all output and on tool calls (checked) | platform.claude.com/docs/en/build-with-claude/effort | "affects **all tokens** … Tool calls and function arguments … Lower effort also means fewer and terser tool calls" |
| Opus 5.5 `medium` vs `high` on agentic coding (checked, via WebFetch summary) | platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence | medium 92.8% at $0.21 per task, high 95.3% at $0.29; "about 70% of the cost per task"; "Lower effort costs less and is often faster" |
| Effort does not always shorten replies (checked) | same effort page | Opus 5: "changing effort does not reliably shorten responses"; Fable 5.2: "Effort barely changes how long the model's replies are" |
| Sub-agents follow `CLAUDE_CODE_EFFORT_LEVEL` (checked) | code.claude.com/docs/en/model-config | "On the main conversation's model, a subagent … runs at the level you pick … If `CLAUDE_CODE_EFFORT_LEVEL` is set, that level applies instead." |
| Effort levels are calibrated differently per model (skill reference, cached 2026-11-03) | bundled claude-api skill, Opus 5.5 / Sonnet 5.5 migration notes | "Effort names don't mean the same amount of thinking across models"; Sonnet 5.5 "levels are recalibrated" |

## Tests Performed

| Test | Command | Result |
|---|---|---|
| (a) Upper bound for `high`→`medium`, thinking only | `python3 -I <scratchpad>/c15/arith.py` (IMPLREADME figures only) | Ceiling 30.9-33.9%; must remove 73.9-80.8% of thinking; `medium` thinking share must be ≤9.9-13.0%; same-step extrapolation 9.8-10.7% |
| Reproduce threat 10's "about 15%" | same script | 14.5% fewer output tokens per visible token, **reproduced (arithmetic)** |
| (b) Non-thinking cut needed beyond the thinking step | same script | Visible output must also fall 17.3-20.2% |
| (b) Public cost ratio → busy time | `python3 -I <scratchpad>/c15/arith2.py` | 27.6% cut gives 23.4-25.7%; 30% gives 25.5-27.9%; 52% gives 44-48% |
| (b) First-token-wait sensitivity | same script | q = 0.2 lowers the all-thinking ceiling to 24.8-27.1% |
| (c) Sonnet 5.5 at 15% faster streaming, same tokens | `arith.py` | 11.1-14.0% saving; must also emit 15.9-18.8% fewer tokens, or stream 36.8-41.7% faster on its own |
| (d) Dilution by test-suite time | `arith2.py` | 3 / 5 / 10-minute suite ×3 drops a 30% token cut to 22.6% / 19.5% / 14.4% |
| (e) Thinking share at `xhigh` 45.6% / `high` 36.4% | python3 read of `pro-data/derived/requests.csv.gz` in place | **reproduced** |
| (e) ~105 output tok/s at any context size, Opus 5.5 and Fable 5.2 | same | **reproduced** with rate = output ÷ whole request time; **not reproduced** with rate = output ÷ streaming time after first token (the design must fix the definition) |
| (e) Busy generating 85-93% | `requests.csv.gz` + `runs.csv` in place | **reproduced** for `fable-implement` (request-in-flight time ÷ busy time) |
| (e) Sub-agents produce ~65% of `fable-implement` output | `requests.csv.gz` in place | **reproduced** |
| (e) Median `fable-implement` run 370 k output tokens; run time follows output tokens | `requests.csv.gz` + `runs.csv` in place | **reproduced** |
| (e) "Sonnet 5.5 streams about 15% faster than Opus 5.5" | `requests.csv.gz` in place, several slices and both rate definitions | **not reproduced** (operator should recheck locally) |
| (e) Basis for predicting `medium` | `requests.csv.gz` + `runs.csv` in place | The records **do not** contain a basis for predicting `medium` |
| Effort semantics, public docs | WebFetch of the effort, cost-optimization and Claude Code model-config pages | Checked 2026-11-29 (quotes above) |

Pro-data was read in place only. No pro-data values are reported here.

## Conclusion

**VALIDATED (mixed).** The risk is real. The requirements' own quantified model cannot predict that the first candidate clears the bar, and the effect that could make it clear is unmeasured for this formula.

**Sub-claims that hold:**
1. **Thinking alone is not enough.** At `high`, thinking alone cannot plausibly deliver 25%. The ceiling is 31-34% even if thinking vanished, lower with any fixed first-token wait, and about 10-11% for a step like `xhigh`→`high` (Why #1-#2).
2. **No basis for a prediction.** The records do not contain a basis for predicting `medium`, and the public figures come from a different harness (Why #4a).
3. **The fixed floor is partly tool-bound.** The three unconditional full-suite runs, the targeted test runs and git/`gh` time are untouched by effort. The fan-out steps (four investigators, the blind reviewer) are token-bound and do shrink. Retry loops can add steps at lower effort (Why #4b-c). Slow suites in the eval repositories can make 25% unreachable (Why #5).
4. **The Sonnet row does not clear on streaming alone.** At the stated 15% it saves 11-14% on equal tokens. It needs 16-19% fewer tokens as well, or 37-42% faster streaming. The 15% figure did not reproduce. Effort levels are calibrated differently per model, so the Sonnet row's token volume cannot be read off Opus 5.5 `high`.
5. **The verdict set is incomplete.** It has no outcome for "quality held, saving under 25%", and the row rule would then reach `low`, which is not in the table.

**Sub-claims that do not hold as blockers:** Lower effort does shorten non-thinking output and tool-call count (public docs, checked). Published Opus 5.5 agentic-coding cost at `medium` is about 72% of `high`, which maps to about 23-26% busy time. So verdict 1 is plausibly reachable for the first candidate, but marginal. The profiles for the rows exist (`.agentfactory/models.json:94-115`), and the effort variable reaches sub-agents per the Claude Code docs.

**What the design must do:**
1. **Write each row's pre-run prediction** with its arithmetic (threat 10 asks for this). The predicted saving is the output-token cut × g, adjusted for request count. For `medium`, state the range: about 10% if only thinking shrinks, about 23-26% at the public cost ratio, up to about 45% at the top of the public range. State that `medium` clears only if non-thinking output also falls about 17-20% or tool calls drop. Label the prediction as a near-bar coin flip, not an expectation.
2. **Record per trial** what explains a miss: thinking and non-thinking output tokens, request count, first-token wait versus streaming time (with the tok/s definition fixed), and tool/test time per step. This decomposes busy time into token-bound and tool-bound parts. The F.2 rule stays as written; the decomposition is diagnostic.
3. **Control speed-item test-suite time.** Admit speed items only where the suite time ×3 is a small share of the run, or report each item's tool-bound share. Otherwise a slow-suite repository decides the verdict mechanically.
4. **Close the verdict gap.**
   - Add a fourth outcome: "a cheaper profile holds quality but saves under 25%". Today's setting stays and the measured saving is recorded.
   - Make `low` a conditional row, run when `medium` holds quality but misses the bar. It is the thinking-level row the arithmetic favors.
5. **Treat the Sonnet 5.5 row as a two-factor change** (model, and sub-agents per threat 9) with its own effort calibration. Re-measure the streaming gap before predicting it, since the 15% figure did not reproduce.
6. **Run every row through an explicit profile**, such as `opus-5-5-medium` rather than the Opus 5.5 default (which is also `medium`). Confirm from the request records that main-session and sub-agent requests both ran at the profile's effort (threat 2), because sub-agents carry about 65% of output.
