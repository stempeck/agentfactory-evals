# Concern #21 Investigation: The over-fitting protections and candidate-rejection rules (7.3, 7.5, 7.6, 8.1–8.7) can be enforced mechanically

**Investigated by**: Sub-agent
**Date**: 2026-11-29

## Verdict: VALIDATED

## Summary

The verdict is mixed, and by the brief's rule a mixed result is VALIDATED. These sub-claims can be enforced mechanically with what exists today, once the project builds them:

- the step-identifier part of 7.3;
- lineage and restore (7.5, 7.6), because af already writes a sha256 of the formula bytes;
- the cap on formula changes per cycle (8.6);
- the periodic baseline re-run (8.7);
- the "held-out results are required" part of 8.2.

The following sub-claims cannot be enforced as written:

1. **"Removes or narrows a check" (7.3).** It has no mechanical definition. An agentfactory formula has no typed "check" element. A `Step` has only `id`, `title`, `description`, `agent`, `needs` and an optional `gate` table (`internal/formula/types.go:113-120`). In `fable-implement`, all 32 steps use only `id`/`title`/`needs`/`description`, and none uses the `gate` table. Its "gates" are ordinary steps whose title contains "GATE". Each check is a shell snippet inside prose, plus sentences such as "manually confirm each failure … matches its entry".
2. **The existing guard does not catch narrowing.** af's only guard of this kind is the improvement "semantics lint" (`internal/cmd/improvement_efficiency.go:42-131`). It compares the step-id set and three counts, it is fail-open, and it runs only inside the continuous-improvement hook, which IMPLREADME requires to be off (Known threat 3). Run against 10 synthetic candidate edits, it judged 7 genuine narrowings or renames as "preserved".
3. **Artifact paths and gates can be checked only partly.** Artifact paths can be diffed only by a heuristic regex over prose. Gates can be diffed for their existence (by step id or title), not for their content.
4. **Isolation (8.1) cannot come from Claude Code permission rules.** The docs call `Read` deny rules "best-effort" and say they do not apply to subprocesses such as a Python script. `/perfeval-agent` runs exactly such a script. Its setup also scans every factory under `$HOME/af/*` and every transcript under `$HOME/.claude/projects`. Held-out public items are committed to the evals repository, and the held-out repository is public on GitHub. So 8.1 needs physical separation (container, volume, no checkout of the repository, limited network egress), which nothing provides today. Even then, each promotion decision leaks held-out information back into the loop.
5. **8.4 is undefined.** "Full-size task" is defined nowhere. Rule 8.4 runs only the current best, so there is no ranking of configurations to compare. Agreement has no statistic. With "a few" (3) tasks, a strict disagreement test fires 22% of the time for two configurations of equal quality.

## 5-Whys Analysis

### Why #1: Why can 7.3's "removes or narrows a check" not be enforced mechanically as written?

The formula has no structured check element, so there is nothing typed to compare.

- **The schema.** `internal/formula/types.go:103-120` (OSS 54e6f11):
  ```go
  type Gate struct { Type, ID, Timeout, Condition string }
  type Step struct {
      ID, Title, Description, Agent string
      Needs []string
      Gate  *Gate
  }
  ```
  There is no artifact field and no check field.
- **The fable-implement formula.** Parsing `internal/cmd/install_formulas/fable-implement.formula.toml` (byte-identical to the installed store copy) with `tomllib` gives:
  - 32 steps, whose only keys are `description`, `id`, `needs`, `title`;
  - steps with a `gate` table: **none**;
  - steps named `gate-*`: 11;
  - 45,108 of the file's 55,841 characters are step-description prose.
- **What a check looks like.** In `gate-5-failing-tests-proven` (formula lines 716-733) the check is a bash one-liner (`test -f $D/test_fail_output.txt && grep -qiE "fail|error" …`), followed by a prose instruction: "Then manually confirm each failure in `test_fail_output.txt` matches its entry in `red_predictions.md`". In `gate-8-blind-review-score` (lines 892-931) the threshold is `[ "$SCORE" -ge 8 ]` in shell, plus "Never accept 7/10 because it's close." A check is therefore a mixture of shell semantics and English instructions. "Narrower" is not a syntactic property of either.
- **af's own two definitions of a gate.** af holds two notions of "gate": a structural `[gate]` table, or a title that contains "gate" (`internal/cmd/formula.go:836-843`; `formula.go:719` labels the second "detected by title heuristic … not by structural `[gate]` definition"). For fable-implement only the heuristic applies.

### Why #2: Why does the guard af already has not close the gap?

af has a guard of this kind, but it compares counts, never blocks, and runs only in a path the project must disable.

- **What it compares.** `internal/cmd/improvement_efficiency.go:42-47` reduces a formula to `StepDigests map[string]string`, `GateSteps int`, `ArtifactPaths int` and `Directives int`. The verdict at lines 109-131 compares the **set** of step ids, but only the **counts** of the other three. It never compares the per-step digests.
- **It never blocks.** Lines 23-25: "None of them can fail the verb: every one degrades to silence". `af improvement complete --help` says "Fail-open: a broken formula still exits 0".
- **Where it runs.** It is called only from `runImprovementCompleteCore` (`internal/cmd/improvement.go:601-658`), the end of the continuous-improvement hook. IMPLREADME Known threat 3 requires that hook off. `/perfeval-agent`'s phase 10 edits the store file directly and never passes through that verb.
- **The skills rely on the model.** The `improve-agent` skill says its "SEMANTICS PRESERVED" item is backed by `af improvement complete` counting "all four" (`internal/cmd/install_skills/improve-agent/SKILL.md:154-157, 254-260`). `/perfeval-agent` has only an instruction to the model: "**Never verify less**: a lever may move, pipeline or shard a check, never drop or narrow it." (`internal/cmd/install_skills/perfeval-agent/SKILL.md:235`; also lines 87 and 152). `perfeval.py` (1,386 lines) contains no check-preservation code. A grep for `narrow|verify less|check_preserv` finds nothing, and its only formula logic is digest matching (`perfeval.py:452-456`).
- **The empirical test.** I re-implemented the lint's four facts in Python with the same regexes and applied synthetic candidate edits (see Tests Performed):
  - "preserved" for: deleting gate 5's manual-confirm sentence; making gate 6's grep always match; lowering gate 8's threshold from 8 to 6; replacing gate 9's body with "Close this step."; renaming the artifact `sideways.md` to a different name (count unchanged, set changed); deleting "Never weaken a test to make it pass."; cutting phase 3 from 4 investigators to 2; deleting run-tests' full-suite run and "ALL TESTS MUST PASS";
  - "CHANGED" only for deleting a gate step and for removing the word GATE from a title.

### Why #3: Why can a stricter diff not simply decide "narrows"?

Whether an edited shell condition or English instruction accepts more states than before is a semantic question. For shell it is undecidable in general (a Rice's-theorem argument, recalled rather than checked). For prose it has no definition at all. A mechanical rule can only be a conservative syntactic proxy, such as "a check-bearing text may not change at all", which treats touching a check as narrowing it. That proxy collides with what the improvement step is allowed and expected to do:

- `/perfeval-agent` explicitly allows a lever to "move, pipeline or shard a check" (SKILL.md:235). A shard rewrites the test command, and a byte-freeze would reject it.
- IMPLREADME's Intended outcome says "Larger gains have to come from a formula that asks for less". The fixed costs it names (Known threat 11: parallel investigation, blind review, pinning tests, the suite run twice) are themselves the formula's verification machinery. The formula's doctrine calls them "load-bearing judgments … redundant (parallel investigators + consensus), adversarial (a blind reviewer…)" (formula lines 23-25). Phase 3's "Spawn 4 investigators" (line 525) sits in a non-gate step.

Whether "4 → 2 investigators" or "run the suite once" counts as narrowing is a policy decision. No diff can recover it from the text.

Artifact paths are also only heuristically extractable:

- af's regex (`improvement_efficiency.go:53`) finds 28 paths in fable-implement.
- These include `D/sideways.md` (a shell-variable alias of `todos/fable-implement/sideways.md`) and the example `bugs/issue-123.md`.
- They miss `.designs/{{issue}}/design-doc.md` and `blind_review_attempt_$ITERATION.md` (line 910).

A set comparison works, but only on a defined extraction rule. The literal phrase "artifact paths" has no machine form.

### Why #4: Why is 8.1 (the improvement step never sees held-out material) not met by anything that exists?

The improvement step is a Claude Code session with shell access, and the only Claude Code controls are not an isolation boundary.

- **`/perfeval-agent` reads everything by default.**
  - Its setup scans `"$HOME"/af/*/.agentfactory/telemetry/steps/"$AGENT".jsonl` across every factory and picks the one with the most records (SKILL.md:31).
  - It passes `--transcripts $HOME/.claude/projects`, i.e. all transcripts for the user (SKILL.md:44).
  - It reads `af telemetry report --agent`, which covers every run of the agent in that factory.
  - It instructs "Run every command inside the factory environment" (SKILL.md:17).

  Any held-out trial run under the same `$HOME`, or in the same factory, is in its default inputs.
- **af agents run with no permission prompts.** They are launched as `claude --dangerously-skip-permissions` (`internal/session/session.go:757`).
- **Claude Code's docs ([permissions](https://code.claude.com/docs/en/permissions), fetched 2026-11-29):**
  - "Claude makes a best-effort attempt to apply `Read(path)` deny rules to all built-in tools that read files like Grep and Glob."
  - "They don't apply to a command that reads files without naming them, such as `grep -r pattern .` … They also don't apply to arbitrary subprocesses that read or write files indirectly, like a Python or Node script that opens files itself."

  `perfeval.py` is such a subprocess.
- **Its [sandboxing](https://code.claude.com/docs/en/sandboxing) docs (fetched 2026-11-29):**
  - "The sandbox covers shell commands only. Claude's file tools, MCP servers, and hooks run outside it … A `denyRead` entry doesn't stop the Read tool."
  - In an unprivileged container, bubblewrap fails, and the workaround `enableWeakerNestedSandbox` is to be used "only … when the outer container already provides the isolation boundary you need".
  - "Don't rely on any of the sandbox's restrictions … to stop a malicious command."
- **Held-out material sits in the repository and on the open web.**
  - Section G: "Items from public repositories are committed." Held-out public items therefore sit in the evals repository's working tree and git history.
  - 6.1: the repository holds the result records and the dashboard, including held-out results.
  - G: "one repository is in the sealed set only". That repository is public, so a session with network access can read it on GitHub.
- **Some exposure no control can remove.**
  - The model may have trained on that public repository. G's training-cutoff rule mitigates this but cannot be enforced against the model's weights.
  - Under 7.4/7.5, every promotion or rejection is a decision taken on held-out results. The current best therefore carries held-out information into the next improvement step. A classic holdout loses validity once it is reused adaptively: Dwork et al., "The reusable holdout: Preserving validity in adaptive data analysis", Science 2015 ([blog](https://research.google/blog/the-reusable-holdout-preserving-validity-in-adaptive-data-analysis/), [arXiv 1506.02629](https://arxiv.org/abs/1506.02629)).

  "Never sees" can be enforced for direct access, not for information flow.

### Why #5: Why do lineage/restore (7.5/7.6) and the 8.4–8.7 rules still need design work, even where they are mechanically possible?

The primitives exist but the records do not, and several terms have no operational definition.

- **7.6, digest.**
  - af hashes the raw formula bytes: `formulaSHA256` → `sha256.Sum256(data)` (`internal/cmd/improvement.go:320-326`).
  - It writes the hash on `instance_start` (`internal/cmd/sling.go:849`; field comment `internal/telemetry/event.go:201-206`: "It hashes the file's RAW bytes and never the parsed formula") and re-hashes it at end (`internal/cmd/done.go:720`).
  - This happens only when telemetry is on ("Inside the gate", sling.go:841), and IMPLREADME Known threat 15 says it is off by default.
  - `perfeval.py:452-456` maps digests to git commits.
  - Nothing in af records a parent digest, the Verdict that produced a version, or scores across cycles. The af `lineage` formula is a memory-succession discipline, unrelated to this.
- **7.6, identity file.**
  - A formula version is also not just the TOML. `af formula agent-gen` embeds "the formula description verbatim" plus the step table in the agent's CLAUDE.md (`af formula agent-gen --help`; `internal/cmd/formula.go:474-516`).
  - `/perfeval-agent` notes that the parity tests stay red "until the operator regenerates the agent" (SKILL.md:220-231).
  - af's digest does not cover the generated identity file.
- **7.5, restore.** The store copy of a shipped formula is not durable. USING_AGENTFACTORY.md:791 says edits to shipped formulas are overwritten "on the next redeploy", and `af improvement --help` says "any redeploy or re-init REVERTS an un-promoted edit". Restore is mechanical only if the project keeps every version's bytes itself and verifies the recorded digest after installing.
- **8.4, undefined and noisy.**
  - "Full-size" appears only at IMPLREADME lines 155, 223, 560 and 579, and is never defined.
  - 8.4 runs only "the current best", so there is no full-size ranking of configurations to compare.
  - Neither the agreement statistic nor what "the item set is revised" means is defined.
  - Chance disagreement, using E's assumed 1-in-5 pair disagreement for two configurations of **equal** true quality: P(the candidate is strictly behind on pass count) is 0.170 at n=2, 0.220 at n=3 and 0.284 at n=5. Ties (which carry no information) are 0.66, 0.56 and 0.43. Promotion would stop on noise roughly once in four or five checks unless a tolerance is set.
- **8.5.** "Same time" has no tolerance, and "on a schedule" sits against "When the loop runs: on demand" (Decisions made) and 2.1. Retiring items changes the denominator of 9.4's trends, so cycles need an item-set version.
- **8.6.** Counting one candidate digest per agent per cycle is trivial. But `/perfeval-agent` instructs "Apply every measured formula lever or decline it with a ledger row" (SKILL.md:237), which conflicts with a cap of 1 unless the project overrides it.
- **8.7.** Trivial to schedule, but it collides literally with 2.3 ("No finished trial is ever run again") unless trial identity includes the cycle.

**Root cause:** the requirements treat "check", "narrows", "full-size task", "ranking agreement" and "never sees" as if they were machine predicates. agentfactory's formula schema has no typed checks. The only existing guard compares counts, never blocks, and lives in a hook the project must disable. Claude Code's permission rules are documented as best-effort, not an isolation boundary. Each of these must be turned into an explicit, pre-registered operational definition, and isolation must be physical. Until then, these rules are enforced by an LLM obeying prose.

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| Step schema has no check or artifact field | `internal/formula/types.go:103-120` | `type Step struct { ID, Title, Description, Agent string; Needs []string; Gate *Gate }` |
| fable-implement uses no structural gate | tomllib parse of `internal/cmd/install_formulas/fable-implement.formula.toml` | `step keys union: ['description','id','needs','title']`; `steps with gate table: []`; 11 `gate-*` ids |
| af's two gate definitions | `internal/cmd/formula.go:836-843`, `:719` | `return s.Gate != nil \|\| stepTitleHasGate(s)`; `strings.Contains(strings.ToLower(s.Title), "gate")` |
| A check is shell plus prose | formula lines 720-733, 897-902 | `test -f $D/test_fail_output.txt && grep -qiE "fail\|error" …`; "Then manually confirm each failure…"; `[ "$SCORE" -ge 8 ]` |
| Existing lint compares counts | `internal/cmd/improvement_efficiency.go:42-47, 109-131` | `GateSteps int; ArtifactPaths int; Directives int`; verdict `before.GateSteps == after.GateSteps && before.ArtifactPaths == after.ArtifactPaths …` |
| Lint never blocks | `improvement_efficiency.go:23-25`; `af improvement complete --help` | "None of them can fail the verb"; "Fail-open: a broken formula still exits 0" |
| Lint runs only in the improvement hook | `internal/cmd/improvement.go:601-658` | `semanticsNote := improvementSemanticsNote(marker.Semantics, after)` inside `runImprovementCompleteCore` |
| Artifact-path regex is heuristic | `improvement_efficiency.go:53` | `` `[A-Za-z0-9_.\-]+(?:/[A-Za-z0-9_.\-]+)+\.[A-Za-z0-9]{1,8}` ``; catches `D/sideways.md`, `bugs/issue-123.md`; misses `.designs/{{issue}}/design-doc.md` |
| perfeval's rule is prose only | `internal/cmd/install_skills/perfeval-agent/SKILL.md:235, 152, 87` | "**Never verify less**: a lever may move, pipeline or shard a check, never drop or narrow it." |
| perfeval.py has no check-preservation code | `perfeval.py` (1,386 lines) | grep `narrow\|verify less\|check_preserv` finds nothing; digest matching at `:452-456` |
| perfeval conflicts with the 8.6 cap | `perfeval-agent/SKILL.md:237` | "Apply every measured formula lever or decline it with a ledger row." |
| perfeval reads all factories and transcripts | `perfeval-agent/SKILL.md:31, 44, 17` | `for f in "$HOME"/af/*/.agentfactory/telemetry/steps/"$AGENT".jsonl`; `--transcripts $HOME/.claude/projects` |
| improve-agent relies on af's counter | `internal/cmd/install_skills/improve-agent/SKILL.md:154-157, 254` | "`af improvement complete` counts all four before and after and reports the delta" |
| Agents run with no permission prompts | `internal/session/session.go:757` | `claude := "claude --dangerously-skip-permissions"` |
| Read deny rules are best-effort, not for subprocesses | https://code.claude.com/docs/en/permissions | "best-effort attempt to apply `Read(path)` deny rules …"; "don't apply to arbitrary subprocesses … like a Python or Node script" |
| Sandbox covers shell only; weak in containers | https://code.claude.com/docs/en/sandboxing | "The sandbox covers shell commands only…"; `enableWeakerNestedSandbox` "only … when the outer container already provides the isolation boundary" |
| Formula digest exists (sha256 of raw bytes) | `internal/cmd/improvement.go:320-326`; `sling.go:849`; `event.go:201-206`; `done.go:720` | `sum := sha256.Sum256(data)`; recorded on `instance_start` only when telemetry is on |
| The store copy is not durable | `USING_AGENTFACTORY.md:791`; `af improvement --help` | "otherwise the `-nt` sync overwrites your edits … on the next redeploy"; "REVERTS an un-promoted edit" |
| Agent identity embeds formula text | `af formula agent-gen --help`; `internal/cmd/formula.go:515-516` | "the formula description verbatim"; `b.WriteString(escapeTmplDelimiters(f.Description))` |
| `af formula validate` checks one file only | `af formula validate --help` | four lamps: parse, ids, needs, cycles; no parent comparison |
| "Full-size" is never defined | IMPLREADME lines 155, 223, 560, 579 | only uses of the term |
| Held-out public items are committed | IMPLREADME §G | "Items from public repositories are committed." |
| Adaptive reuse of a holdout leaks | Dwork et al., Science 2015; https://arxiv.org/abs/1506.02629 | "the moment a team modifies their model based on a previously observed holdout score, they create a dependency…" (Google Research blog summary) |

## Tests Performed

All temporary files are under the worktree's git-ignored `.agentfactory/agents/rootcause-all/.runtime/scratch/c21/`. The formula was read, never written.

| Test | Command | Result |
|---|---|---|
| Structural fields of fable-implement | `python3 -I -c 'tomllib.load(...)'` over the store formula | PASS (informational): 32 steps; keys `description,id,needs,title`; 0 steps with a gate table; 11 `gate-*` steps |
| Artifact-path extraction | regex over step descriptions | 24 literal `todos/fable-implement/*` paths + 4 `$D/*` aliases; af's regex yields 28, including `D/…` aliases and the example `bugs/issue-123.md` |
| af semantics lint on N1: delete gate 5's manual-confirm sentence | `python3 -I .runtime/scratch/c21/lint.py <formula>` (re-implements `improvement_efficiency.go:53,60,73-131`) | **preserved** (text changed, 160 bytes removed) — narrowing missed |
| N2: gate 6 `grep -qiE "pass\|ok"` → `"."` (always passes) | same | **preserved** — narrowing missed |
| N3: gate 8 `-ge 8` → `-ge 6` | same | **preserved** — narrowing missed |
| N4: gate 9 body → "Close this step." | same | **preserved** — check removed, missed |
| N5: rename `sideways.md` → another name everywhere | same | **preserved** (path count 28→28; path *set* differs) — artifact-path change missed |
| N6: drop "GATE" from gate-3's title | same | CHANGED — caught |
| N7: delete step `gate-6-target-tests-pass` | same | CHANGED — caught |
| N8: delete "Never weaken a test to make it pass." | same | **preserved** — missed |
| N9: phase 3 "Spawn 4 investigators" → 2 | inline harness importing lint.py | **preserved** — whether this narrows is a policy question |
| N10: delete run-tests' full-suite run and "ALL TESTS MUST PASS" | same | **preserved** — check removed, missed |
| 8.4 chance disagreement (equal-quality configs, E's 1-in-5 pair disagreement) | exact binomial in `python3 -I` | P(strictly behind) n=2: 0.170, n=3: 0.220, n=4: 0.257, n=5: 0.284, n=10: 0.353; P(tie) n=3: 0.56 |
| Installed skills and formula are byte-identical to the OSS tree | `cmp` | identical: perfeval-agent, improve-agent, fable-implement formula |

## Conclusion

**VALIDATED.** The risk is real for the core sub-claims. Each sub-claim stands as follows:

| Sub-claim | Holds mechanically? | Basis |
|---|---|---|
| 7.3 step identifiers | Yes | Exact id-set (and `needs`) diff from the parsed TOML; af's lint already compares the id set (`improvement_efficiency.go:133-143`) |
| 7.3 gates | Partly | Gate *existence* via af's `stepHasGate` set (not count); gate *content* only by freezing bytes |
| 7.3 artifact paths | Partly | Only as a set diff over a defined regex with alias and template resolution; af's count comparison misses renames (N5) |
| 7.3 removes or narrows a check | **No** | No typed checks; narrowing is semantic; 7 of 10 synthetic narrowings pass af's lint; any proxy over-rejects levers perfeval allows (move, pipeline, shard) |
| 7.5 discard, record, restore | Yes, if built | Needs a project-owned content-addressed formula store; af's store copy is overwritten on redeploy |
| 7.6 lineage | Yes, if built | af supplies the sha256 digest (telemetry on only); parent, Verdict and score links do not exist; a version must also cover the generated CLAUDE.md |
| 8.1 never sees held-out | **No**, not with existing controls | perfeval reads every factory and transcript under `$HOME`; Read deny rules are best-effort and skip subprocesses; held-out items are committed and public; promotion decisions leak adaptively |
| 8.2 promotion requires held-out | Yes | A promotion function that refuses without held-out results including at least one held-out-repository item; whether 7.4's busy-time clause applies per held-out repository is undefined |
| 8.3 per-repository reporting | Yes, for generated text | Group by repository; free-text claims (Verdict prose, PR body) only if template-generated |
| 8.4 full-size ranking check | **No** | "Full-size" undefined; only the current best runs, so there is no ranking; no agreement statistic; 22% chance alarm at n=3 |
| 8.5 add and retire on schedule | Yes, after definitions | "Same time" needs a tolerance (D's noise floor); "schedule" must be every N cycles to stay on demand; item set must be versioned |
| 8.6 cap 1 per agent | Yes, trivially | One candidate digest per agent per cycle; must override perfeval SKILL.md:237 |
| 8.7 periodic baseline re-run | Yes, trivially | Trial key must include the cycle so 2.3's "never run again" applies within a cycle |

**What the design must do:**

1. **Make 7.3 a script-side gate, not an LLM instruction.** The script runs it on candidate versus parent before any trial and rejects on any of these, recording `rule-id + step-id` (ids and counts only, no prose) as the reason:
   - (a) the step-id set differs;
   - (b) the gate set differs, where the gate set is the ids for which af's `stepHasGate` is true, compared as a set; or any gate step's `title+description` sha256 differs (gate bodies frozen);
   - (c) the artifact-path set differs, using af's regex with `$VAR/` aliases resolved and `{{var}}`/`$VAR` templates normalised, compared as a set and not a count;
   - (d) a pre-registered operational definition of "check" is violated:
     - every fenced code block containing a verification idiom (`test -f`, `grep -q`, numeric comparisons, `<TEST_*CMD>`, exit-status tests) must appear byte-identical somewhere in the candidate (multiset containment, which permits "move");
     - every sentence carrying a verification modal (MUST, MANDATORY, Never, Do NOT, confirm, verify) must survive, as must the integers it contains (investigator counts, retry limits, thresholds);
     - the protected-directive count must not fall.

   Then, **as an operator decision**, either accept that this rejects "shard", "pipeline", fewer-investigator and single-suite-run levers, or pre-register a short allow-list of transformations that are mechanically recognisable (for example, a shard whose union equals the original command). Without that decision, 7.3 and the "formula that asks for less" goal pull against each other.
2. **For 7.5/7.6, keep an append-only `lineage` record** with one row per version: formula sha256, parent sha256, generated-identity sha256, the Verdict's digest (raw text in the git-ignored store), lever and controller, status (candidate, promoted, rejected, restored), reason, cycle created, and the item-set version. Keep a content-addressed copy of each formula's bytes; these are public, MIT-licensed OSS text, still subject to the pre-push private-data marker check of Seed data rule 5. Scores are joined by digest from trial records (5.5 already records the digest). Telemetry must be on in every trial. After every `af install`, the script writes the configuration's formula bytes, re-runs agent-gen, and checks that the `instance_start` digest equals the expected one, failing the trial as infrastructure-invalid otherwise. Restore is the same operation with the parent's bytes.
3. **For 8.1, isolate physically.**
   - Run held-out trials in a separate factory (preferably a separate container) whose raw store is on a separate volume.
   - Run the improvement step in its own container that mounts only a tuning-only export: filtered step records and report, tuning-trial transcripts and payloads, and the formula text. Do not mount the evals checkout (which holds committed held-out items and results), `pro-data/`, the held-out factory or the full raw store.
   - Limit network egress to the model API, and deny the WebFetch and WebSearch tools.
   - Treat Claude Code deny rules and the sandbox as defence in depth only, citing the docs above.
   - The step's only output is a candidate TOML (plus its Verdict), which then passes through rule 1.
   - Rejection reasons fed back to the next improvement step must not name held-out items.
   - Cap how many promotion decisions consult the same held-out set before it must be refreshed through 8.5, and state that the held-out guarantee is about access, not about information flow.
4. **For 8.4:**
   - Define a full-size task, for example an admitted eval item above a pre-registered reference-diff size or baseline busy-time threshold, graded by C1 and C2.
   - Run both the current best and the configuration it displaced (or the baseline) on the same k tasks.
   - Define agreement as an order on (pass count, then median busy time) with a tolerance taken from the noise-floor run, and report the chance-alarm rate for the chosen k.
   - Define "item set revised" as a new item-set digest whose re-run agreement check passes, so that a cosmetic edit cannot re-enable promotion.
5. **For 8.5:** set the "same time" tolerance from D's noise floor, schedule as "every N cycles", admit new items through the 3.3–3.4 pipeline, and version the item set on every cycle record.
6. **For 8.6:** count candidate digests per agent per cycle, and tell `/perfeval-agent` to apply only the Verdict's lever, overriding SKILL.md:237.
7. **For 8.7:** key trials by (cycle, item, configuration, repeat), and re-run the baseline every N cycles.
8. **For 8.2/8.3:** the promotion function must refuse without held-out results including at least one item from the held-out repository. Decide in advance whether 7.4's busy-time clause is judged on the held-out set as a whole or per held-out repository. Generate every claim from a template that lists its repositories.
