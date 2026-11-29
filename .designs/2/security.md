# D5 — Security

Vocabulary is in `api.md`. Security here covers four walls the source asks for: between a trial
and real systems (AC-1.3), between a trial and anything newer than its starting state (AC-3.7,
C-T-16), between private material and the public repository (AC-1.5, C-SEED-4, C-SEED-5), and
between the improvement step and the held-out set (AC-8.1).

## Threat model

Assets:

| Asset | Why it matters |
|---|---|
| The two real repositories | the acting identity on this machine has admin on both, and `agentfactory-evals` `main` has no protection (snapshot fact 5, section 7c) |
| The subscription token | spends the operator's weekly limit (AC-10.1) |
| `pro-data/` | private source code, issues and reviews (C-SEED-9: scrubbed is not publishable) |
| The host | the control container holds the runtime socket |
| Validity | a trial that saw the fix, or an improvement step that saw held-out results, produces a number that looks like evidence |

Actors, none of them hostile by intent:

| Actor | Capability | Treated as |
|---|---|---|
| The agent under test | launched with every permission check bypassed (`$A/internal/session/session.go:757`); has passwordless sudo in the container (`$A/Dockerfile:55-56`); acts on text from public issues | untrusted code with a network connection |
| The improvement session | a model session that reads bundles and writes a formula edit | untrusted for what it reads; its output passes `guard` |
| Harness code and its contributors, human or agent | read access to `pro-data/` when the setting points at it | error-prone: C-SEED-4 names "an agent copying a transcript into a test fixture" |

Surfaces: trial factory to control container (streams only, api.md D1.4); trial factory to the
network; trial factory to GitHub; control container to host (the socket); working tree to the
public remote (a push).

Material read out of a trial factory is data, never a path: the collector reads archive members
one by one into the bundle, rejects absolute paths, parent references and non-regular files, and
never unpacks agent-written archives onto the host.

Decision points: D5.1 the isolation boundary, D5.2 GitHub credentials, D5.3 the subscription
credential, D5.4 hindsight and egress, D5.5 the privacy wall, D5.6 held-out sealing, D5.7 stored
credentials, D5.8 images and supply chain.

## D5.1 The isolation boundary

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. One container per trial from an immutable image; no bind mount, no runtime socket, not privileged; removed after its bundle is sealed | the assessment's Candidate 0 | State from an earlier trial is absent by construction. The agent is root-equivalent inside, so the container wall is the only wall | **Recommended** |
| B. One long-lived factory with a scrub between trials | — | The scrub list is agentfactory's inventory, not this project's (`$A/internal/config/paths.go:13-82`), and `af` offers no verb to empty the vault (`$A/internal/cmd/memory.go:103-208`) | REJECTED: `elevation_assessment.md`, Verdict "Required (Candidate 0)" |
| C. One container per lane with a directory snapshot restored before each trial | the assessment's named fallback | Same invariant at a weaker boundary: processes and the telemetry backend's data persist | Fallback only (scale.md D4.3) |
| D. One virtual machine per trial | — | A stronger wall. A second virtualisation tool on the host | REJECTED: fails AC-1.4 (extra tool) |

`Constructor.start` asserts the construction before launch, as a check and not as a cleaner: the
vault directory holds no note (C-T-1), the step-record directory holds no record (C-T-16), and
`origin` is the trial repository. A failed assertion is a harness fault; it is never repaired in
place.

No model session ever runs in the control container (api.md risk R1.3). The improvement session
runs in the analysis container, which has no socket and no mount.

## D5.2 GitHub credentials

AC-1.3 forbids a trial to open "a pull request or issue on a real repository". Any real public
repository is in reach of that sentence, not only the operator's two: the items come from public
projects, and an agent that files an issue upstream has broken the requirement in public.

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. The operator's own token, with a check that the remote URL is a sandbox URL | — | No setup. The token has admin on both real repositories (snapshot fact 5); a URL check on `origin` does not bind `gh --repo` | REJECTED: fails AC-1.3 |
| B. A sandbox identity with a classic token | Candidate 1 as the assessment states it | Cannot push to the real repositories. A classic token of any identity can still open an issue, or a pull request from a fork, on any public repository [UNVERIFIED in this session; it is how public contribution works] | REJECTED: fails AC-1.3 for public repositories unless spike S6 shows the token is refused |
| C. A sandbox organisation and a token whose write access is limited to that organisation's repositories | a fine-grained token, or equivalent | Writes outside the sandbox are refused by GitHub, not by the harness. Reads of public repositories remain (D5.4). Token types and their scoping were not checked [UNVERIFIED; also the assessment's own caveat on Candidate 1] | **Recommended**, conditional on S6 |
| D. A GitHub App on the sandbox organisation, minting one token per trial scoped to that trial's repository | — | Also stops one trial reading another trial's repository, which C needs a scheduler rule for (scale.md D4.1). Token lifetime against trial length is [UNVERIFIED] | Recommended upgrade when lanes exceed 1 |
| E. No GitHub: a local git remote and a stand-in for `gh` | — | No credential at all | REJECTED: violates C-T-12 ("The throwaway remote has to be a GitHub repository") |

This sharpens the assessment's Candidate 1. Its "Category eliminated? YES" holds only for a
credential that cannot write to a public repository outside its owner. Disjoint identities alone
do not give that.

Preflight, run by `doctor` and before every cycle, refusing with no override (ux.md R3.1):

1. The trial token's login is not the owner of, and has no push permission on,
   `stempeck/agentfactory` and `stempeck/agentfactory-evals`. Read-only probe.
2. The trial token is refused when it tries to open an issue on a probe repository: a public
   throwaway repository that the operator creates outside the sandbox organisation for this
   purpose. This is the only safe way to test a write refusal; the probe is never a real
   repository.
3. The sandbox organisation holds no repository other than trial repositories and forks.

The trial repository is private, is created by the control container, receives the item's
starting state as a single commit with a fixed author and date (so `checkout_commit` is equal
for every trial of the item, C-T-17, and no later ref exists, C-T-16), and is removed after the
bundle is sealed. A pull request cannot be assumed deletable [UNVERIFIED], which is why the unit
of removal is the repository.

The delivery credential (AC-7.7) is a different setting (api.md D1.6), is read only by the
delivery step in the control container, and is never an argument of `Constructor.start`. A unit
test asserts the delivery code contains no merge call.

## D5.3 The subscription credential

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. A token from `claude setup-token`, injected into the trial factory's environment at creation | `CLAUDE_CODE_OAUTH_TOKEN` (snapshot fact 17, section 8b) | A dedicated, revocable credential. The agent can read it, since it runs with it | **Recommended** |
| B. Copy the host's Claude Code credentials file into the container | — | No extra token. It is the operator's full login; on macOS it is in the Keychain, not a file (snapshot 8b) | Not recommended; it is the fallback if spike S2 shows the environment token does not reach the tmux-launched session |
| C. Put the token in the image | — | Nothing to inject | REJECTED: fails AC-6.4 (an image is stored material; assessment Q4 (ii)) |
| D. An API key | — | Simple, documented for headless use | REJECTED: fails AC-10.1 ("No separately billed key is used") |

Before every launch the harness asserts that `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`,
`ANTHROPIC_BASE_URL` and the cloud-provider selectors are absent or empty in the trial factory's
environment and in the profile it wrote, because any of them outranks the subscription token and
bills elsewhere (snapshot fact 17). Fast mode is forced off in every profile (api.md D1.5) and
checked afterwards on every request (data.md D2.3).

## D5.4 Hindsight and egress

Construction removes every in-container channel of C-T-16: later refs (the repository is one
commit), earlier output and earlier telemetry (the factory is new), and the vault (C-T-1). It
does not remove the network. Three channels stay open however the factory is built:

- the upstream public repository, readable anonymously and with any token (`git clone`, `gh`,
  `curl`), which holds the merged fix;
- package registries, which serve later releases of the very project under repair;
- web search and fetch tools of the model session.

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. Detect and void: scan every tool input and web-tool result in the trial's transcripts for the item's `forbidden_refs` | a hit makes the attempt `invalid contaminated` (data.md D2.3) | Needs nothing in the container; covers all three channels, including server-side search. It is after the fact, and a false hit costs a re-run | Required in every option below |
| B. A plus a host allow-list on egress: the model provider and GitHub only | the trial factory sits on an internal network whose only exit is a filtering proxy | Closes registries and the open web. Dependencies are already in L2. GitHub stays reachable, so the upstream repository does too | **Recommended** |
| C. B plus path-level filtering of GitHub to the sandbox organisation | a TLS-intercepting proxy and its certificate in the trial factory | Closes the upstream repository as well, and is a second lock on D5.2. Interception changes the agent's environment and may break tools [UNVERIFIED] | Not recommended for increment 1; adopt if option A reports hits |
| D. No egress but the model provider | — | Closes everything | REJECTED: violates C-T-12 (the agent opens its pull request with `gh` on GitHub) |

Whether Claude Code and `gh` work through a proxy in the trial factory is [UNVERIFIED]: spike S5.
If it fails, option A alone runs and the cycle's `egress_policy_id` says so; results under
different egress policies are not compared (`start_digest` differs).

Training-data contamination is not this channel and is not closable: C-WE-E2 and C-WE-G ask that
it be labelled, which the item's `contamination` label does (data.md D2.5).

## D5.5 The privacy wall

Three mechanisms, because C-SEED-4 says the ignore rule "does not stop an agent copying".

**Structure.** Tracked records have no free-text field (data.md D2.2). Fixtures are produced by
generators that take no seed file as input (data.md D2.7). The control container mounts
`$EVALS_PRO_DATA` only when the setting is present, read-only apart from the two subtrees
data.md D2.5 names; a trial factory and the analysis container never receive it.

**The marker check** (C-SEED-5), `./evals check-private`, run by the pre-push hook and by CI:

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. One tracked file holding structural patterns in clear and specific private values as hashes | patterns for the key names that carry account and organization ids and for identifier shapes; SHA-256 of each private literal (ids, production-factory paths), matched by hashing candidate tokens and path prefixes of every tracked file | The file is publishable: a hash of an identifier does not reveal it. One tracked file, as required | **Recommended** |
| B. One tracked file holding the private literals | — | Simplest matcher. The file itself would publish what it guards | REJECTED: violates C-SEED-4 (nothing from `pro-data/` in a tracked file) |
| C. The marker list in a git-ignored file | — | Nothing published. Absent in CI and in a fresh clone | REJECTED: violates C-SEED-5 ("The markers are listed in one tracked file") |
| D. Rely on `.gitignore` | — | — | REJECTED: violates C-SEED-5 |

The hashes are produced on the operator's machine by a command that reads `pro-data/` and
prints only digests. The check also asserts that no file under `results/` was modified or
deleted (data.md D2.2) and that no tracked file is a formula or source file of agentfactory, by
digest against the pinned install's file list (AC-1.1).

**Design artifacts.** Files under `.designs/` are tracked and public (C-INF-1). `source.md` and
`audit.md` hold verbatim requirement text and stay unstaged until the operator answers C-INF-2.

Private items (C-WE-G) run "only on the operator's machine". Their images hold private source and
are never pushed (D5.8). Their trial repository would put that source in a private repository
under the sandbox organisation; whether that is acceptable is the operator's call (assessment,
Candidate 1, Q4). Until answered, `admit` refuses to run an item marked private, and the
history-check cases of C-WE-D are graded locally without any repository (they need no agent run).

## D5.6 Held-out sealing

| Option | Shape | Trade-offs | Verdict |
|---|---|---|---|
| A. The improvement session runs in an analysis container constructed from tuning-set bundles only | the builder copies in the bundles the split manifest marks `tuning`, and nothing else from the checkout | "Never sees" is true by construction: held-out items, graders, results and the held-out repository are not in the container. Same invariant as the trial frame | **Recommended** |
| B. A filter over one shared store or factory | `--tuning-only` | Less copying. One missed path leaks | REJECTED: `elevation_assessment.md`, Candidate 0 deletion ledger (f) |
| C. Encrypt held-out bundles at rest | — | Defence in depth. Key handling for an unattended run | Not recommended; A leaves nothing to decrypt |

The analysis container has no GitHub credential and no mount, and its egress is the model
provider only. Held-out trial records are public once pushed, so the session is launched by the
harness with a settings file that denies the web tools (`claude --settings`, snapshot 4b)
[UNVERIFIED that a deny rule covers both tools], and its transcript is scanned for this
repository's name afterwards; a hit discards the candidate with that reason.

What leaves the analysis container: the Verdict text and at most one edited formula file per
agent (AC-8.6). The formula passes `guard` (AC-7.3) before it becomes a candidate.

## D5.7 Stored credentials

AC-6.4: "Nothing stored contains a credential." The agent can print its own environment into a
transcript, so the bundle cannot be assumed clean.

At sealing, the collector replaces every occurrence of the injected secrets (exact value, and
its base64 and URL-encoded forms) and every string matching a credential pattern with a fixed
placeholder, records the count in the manifest, and scans again. A second scan that still finds
something is a fault: the bundle is not sealed and the trial factory is kept (ux.md D3.7).
A unit test plants a token-shaped string in a synthetic transcript and expects the placeholder.
Tracked records cannot hold a credential (no free text).

## D5.8 Images and supply chain

- Images are built before any credential exists and with no secret build argument. The
  agentfactory clone inside L1 is anonymous (the repository is public, snapshot 7c).
- Images are never pushed. L2 and L3 of a private item hold private source.
- agentfactory is pinned by commit id, not by branch or tag. Its bootstrap verifies its own
  downloads by checksum (for example the Claude Code pin, `$A/quickstart.sh:105-106`).
- The grading harness is pinned by version and hash in the control image.
- Claude Code does not update itself inside a factory (`$A/quickstart.sh:547`).

## Reversibility

| Decision | Rating | Why |
|---|---|---|
| D5.1 boundary | Moderate | the fallback ladder exists; moving down it weakens the wall |
| D5.2 credential type | Easy to tighten, Difficult to recover from a breach | an issue filed upstream cannot be unfiled |
| D5.3 token injection | Easy | |
| D5.4 egress policy | Easy between cycles | part of `start_digest` |
| D5.5 marker file | Moderate | hashes must be regenerated when the private set changes |
| D5.6 constructed view | Easy | |

## Dependencies

Provides: the credential split and preflight (to D1, D3); the egress policy and `forbidden_refs`
scan (to D2 statuses, D6 collection); the marker check and the record schema's no-free-text rule
(to D2); the constructed tuning view (to D6).

Requires: the trial-factory contract (D1.4); `StartSpec`, item labels and the split manifest
(D2); lanes (D4); the bootstrap's credential mechanics and the proxy spike (D6).

## Risks

| Id | Risk | Severity | Mitigation |
|---|---|---|---|
| R5.1 | The trial token can open an issue or pull request on a public real repository | Critical | D5.2 option C with preflight probe 2; D5.4 option A also flags any `gh` write that names a repository outside the sandbox; no cycle starts until S6 passes |
| R5.2 | A trial reads the merged fix over the network | High | D5.4 A and B; the residual (GitHub reads) is detected, voided and counted in every report |
| R5.3 | The agent leaks the subscription token | Medium | a dedicated, revocable token; egress allow-list; redaction at sealing; the trial repository is private and removed |
| R5.4 | Private source reaches GitHub through a private item's trial repository | High | refused until the operator decides (D5.5) |
| R5.5 | A container escape | Low | no socket, no mount, not privileged; otherwise the runtime's own boundary |
| R5.6 | `guard` passes a candidate that narrows a check in prose | High | conservative rejection (api.md D1.3); the held-out set and the unmerged pull request are the later controls |
| R5.7 | The marker check misses private text that is not an id or a path, such as a line of source | Medium | the structural wall: no free text in records, generated fixtures only, read-only mount |
| R5.8 | The improvement session finds held-out results on the public repository | Medium | D5.6: web tools denied, model-provider egress only, transcript scan |
