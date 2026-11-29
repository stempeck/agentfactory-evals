## Issue
Design for #2 - Initial requirements
https://github.com/stempeck/agentfactory-evals/issues/2

The issue delegates its requirements to a local, git-ignored requirements file (kept out of this
public repository). In one sentence, from the repository's public `README.md`: answer with
evidence what the best way is to make each agentfactory agent faster without reducing the
quality of what it produces. `agentfactory-evals` does that by running agentfactory's shipped
agents on real, mechanically graded tasks under different model profiles and recording quality,
time and tokens. This design covers all four increments and details increment 1: one script that
runs a resumable cycle for `fable-implement` and reaches the first decision (does the next lower
thinking level hold quality and save at least 25% of busy time).

## Root cause
- **Primary (analyst, 21/21 concerns validated):** the requirements use agentfactory as the
  experiment harness, but agentfactory is the system under test. Every experimental guarantee
  (pin, profile, reset, measurement, transcript copy, stop, validity check, isolation, analysis,
  privacy gate) was handed to an agentfactory or Claude Code switch that the trial itself can
  change or that does not do what is needed. See `.analysis/2/rootcause_analysis.md`.
- **Architecture elevation verdict: Frame-lift required.** A trial's start state must be
  *constructed, never cleaned*: `af sling --reset` spares the memory vault, `af memory` has no
  verb that empties it, and the learned-data cache is rewritten from step records at every step
  close. The list of places a factory keeps state belongs to agentfactory and changes with each
  pinned version, so cleaning cannot be made complete.

## Proposed solution
- One new factory container per trial attempt, from an immutable image holding agentfactory at
  its pin, the item's repository at its starting commit and an initialised factory.
- The trial repository's only remote is a local bare repository seeded with that one commit;
  the task is given as plain text; a `gh` stand-in records `pr create` and fails everything else.
  The container reaches the model provider and nothing else: no GitHub credential, no real `gh`.
- Web tools and connectors are denied by root-owned managed settings; the agent runs as a user
  without `sudo`; any web-tool or `mcp__` call voids the attempt.
- A root-owned in-container monitor watches the run, copies step records, telemetry, transcripts
  and formula text out as one sealed archive; the container is then removed, the collected diff
  graded, and one immutable result record written.
- A planner runs every item once under the baseline first; decision rules fixed in the cycle
  manifest are evaluated only when a stage completes; the report is generated from tracked
  records alone and prints the claim limit computed from the actual item count and measured
  disagreement rate (never a fixed figure).
- 10 implementation phases. Nothing has been run (no container runtime on the design machine),
  so the plan starts with spikes, and no cycle starts until the required ones pass.

## Cross-review
Round 1: the analyst (`rootcause-all`) reviewed the design against its own 21-concern analysis —
2 CRITICAL, 7 HIGH, 6 LOW. Both CRITICAL and all 7 HIGH are incorporated (commit `358db91`);
LOW L-4 and L-6 were fixed as defects.

| Finding | Resolution |
|---|---|
| C-1 GitHub trial remote not needed; keeping it makes network hindsight a deny-list | Local bare remote, `gh` stand-in, plain-text task, model-provider-only egress. Removes the sandbox organisation, spike S6 and the Critical real-repo-write risk. Departs from the wording of threat 12 — operator question 12 |
| C-2 Web tools and connectors not denied; a proxy cannot stop server-side search | Root-owned managed settings, no-`sudo` agent user, void rule for web-tool / `mcp__` calls, a probe per settings key |
| H-1 Usage-limit stop ignores auto-continue and the watchdog nudge | Auto-continue off; monitor tears down before the 300 s nudge; limit type recorded |
| H-2 Infeasible sizing; printed claim limit overstated | Exact McNemar / t sizing, `screen-v1` simulated, computed claim limit (a 10-item screen sees ~58 points at 80% power, not ~35) |
| H-3 C1 prediction keeps the test patch's paths | Prediction excludes every test-patch path; collision fixture; spike S7 |
| H-4 Time cap ignores each item's suite time | Cap per (agent, item), including three suite runs |
| H-5 Privacy wall unkeyed and client-side | HMAC-SHA-256 marker digests, CI check on every push/PR, branch ruleset read back by `doctor` |
| H-6 Infrastructure classifier has never seen an error record | Fault-injection spike; scrubbed transcripts as per-version fixtures; unknown shape is invalid |
| H-7 Cross-model rows on pre-cutoff items | Date rule that filters, not labels; post-cutoff set required first — operator question 14 |

Not incorporated this round (open for a round 2): L-1 fidelity gate, L-2 forced sub-agent model,
L-5 item image as base; L-3 partly delivered. The six dimension files predate cross-review and
were not rewritten; where they differ, `design-doc.md` governs.

## Operator decisions needed
- **14 open questions** in `design-doc.md` → "Open questions for the operator". Q1 (container
  runtime as a prerequisite), Q2 (branch ruleset on `main` + privacy key) and Q4 (which
  repositories supply items) block the first trial or cycle.
- **Q13 — publishing requirement text.** Five files reproduce the git-ignored requirements file
  nearly whole and are deliberately **not** committed (held back by `.designs/2/.gitignore`):
  `source.md`, `verification.md`, `audit.md`, `synthesis-checklist.md`, `design-doc.full.md`
  (the verbatim-quote rendering of `design-doc.md`). They exist on the machine that ran the
  design. Do not force-add them unless the operator approves publication.

## Artifacts
- .designs/2/design-doc.md
- .designs/2/cross-review/
- .analysis/2/rootcause_analysis.md (and `rootcause_concern_*.md`)
- .designs/2/ dimension analyses (`api.md`, `data.md`, `ux.md`, `scale.md`, `security.md`,
  `integration.md`), `elevation_assessment.md`, `six_sigma_gaps.md`, `codebase-snapshot.md`
- .designs/2/design-refinement-progress.md

🤖 Generated with [Claude Code](https://claude.com/claude-code)


---

<details>
<summary>Provenance: original PR description (pre-cross-review, retained)</summary>

Root cause analysis for 2.
See .analysis/2/rootcause_analysis.md for synthesized findings and solution.

- 21 concerns, each investigated in its own file (`.analysis/2/rootcause_concern_1..21.md`); all 21 VALIDATED with evidence, sub-claims that held are listed under "Ruled out".
- Primary root cause: the requirements use agentfactory as the experiment harness while it is the system under test; no project-owned trial boundary exists. Four contributing factors (undefined decision-layer terms and unchecked statistics; recalled external facts; wrong experimental unit and unmeasured budget; privacy/scope rules with no enforcement point).
- Solution: one design, 15 dependency-ordered steps with a Files to Modify table, snippets, enforcement level per step, verification steps and a map to the increment acceptance criteria. Picks that change IMPLREADME readings are listed as decision-record rows for operator confirmation.
- Increment 4 graders for non-implement agents are out of scope and flagged.

This branch is shared with the rapid-soldesign-plan run, so it also carries that run's `.designs/2/` commits.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


</details>
