# Concern #19 Investigation: The public repository stays free of production and private material, and the code and tests work without `pro-data/`

**Investigated by**: Sub-agent
**Date**: 2026-11-29

Requirements covered: IMPLREADME 1.5, 6.1, 6.4, "Seed data" rules 4 to 9, G (private items), Environment.

Path placeholders. This file is committed to a public repository, so it contains no absolute host paths:
- `<factory-root>` is the main checkout, which also hosts the dev factory.
- `<worktree>` is this analysis worktree, `.agentfactory/worktrees/wt-7c41f0`.
- `<oss>` is the open-source agentfactory clone at HEAD `54e6f11`.

Privacy: comparisons with `pro-data/` are reported only as identical, differs or no counterpart. Marker findings are reported only as a class and a file name. No value found in any file is reproduced here.

## Verdict: VALIDATED

The verdict is mixed, and VALIDATED was chosen under the brief's rule for mixed results. Of the sub-claims below, S1, S5 and S6 hold or can be met. S2, S3, S4 and S7 are real risks or contradictions that the design must resolve.

## Summary

**Nothing from `pro-data/` has been committed so far.** Three of the six tracked `.agentfactory/*.json` files have a counterpart in `pro-data/factory-config/`, and all three differ both byte-wise and after JSON normalisation. The other three have no counterpart. The tracked config names only agents that ship with the open-source agentfactory. `IMPLREADME.md` and `pro-data/` appear in no commit on any ref. A class scan of the full history (`git log --all -p` plus commit messages) and of the public issue and PR text found no account or organisation id, UUID, token, or production-factory path. It found only:
- a loopback telemetry endpoint;
- `file:` secret indirections;
- dev-checkout paths in one unpushed local commit and in issue #2.

One adjacent finding: one non-noreply email address sits in the author or committer metadata of 6 of the 9 commits on `origin/main`. It is the repository owner's commit identity, not pro-data.

**The mechanism in rule 5 does not exist, and cannot be guaranteed as written:**
- There is no pre-push hook anywhere.
- In every af agent session, git's hook lookup is moved to `<factory-root>/.agentfactory/githooks` through `GIT_CONFIG_*` environment variables. That directory holds only `pre-commit` and `prepare-commit-msg`. A pre-push hook configured by the project would therefore never run when an agent pushes, which is exactly the case that matters.
- Client-side hooks are skipped by `--no-verify` and are not set up in a fresh clone.
- github.com offers no server-side custom-pattern blocking for a public repository owned by a personal account. Push rulesets cover private and internal repositories only, and pre-receive hooks are a GitHub Enterprise Server feature.
- The repository has secret scanning and push protection on. Both detect only known secret formats.
- `main` is unprotected, with 0 rulesets and 0 workflows, and the shipped formulas push straight to the default branch.

**Rule 5 is also narrower than rule 4.** It scans tracked files only. Commit messages, PR text and issue text are not covered, and PRs and issues never pass through `git push`.

**"Markers listed in one tracked file" contradicts 1.5 if the markers are literal ids.** It has to be resolved with keyed digests, plus narrow class rules.

**Rules 6 and 7 can be met.** `pro-data/` is absent from this worktree as rule 6 predicts, and no code exists yet to break either rule. One trap: the `pro-data/` ignore pattern does not match a symbolic link named `pro-data`. A symlink is the obvious worktree workaround, and it would be committable.

## 5-Whys Analysis

### Why #1: Is anything private in the public repository today? (S1: 1.5, 6.1, rule 4)

No pro-data material was found.

- **Tracked config against `pro-data/factory-config/`:**

  | Tracked file | Result on `origin/main` (bf413de) | Result at PR #1 (90bdc3d) |
  |---|---|---|
  | `dispatch.json` | differs | differs |
  | `factory.json` | no counterpart | no counterpart |
  | `messaging.json` | no counterpart | no counterpart |
  | `models.json` | differs | differs |
  | `startup.json` | differs | differs |
  | `telemetry.json` | no counterpart | no counterpart |

  Two comparisons were run: a byte comparison (`cmp`) and a JSON-normalised one (parse both files, compare the objects). Both report "differs" for all three counterparts. Limitation: "differs" does not rule out shared sub-trees. Partial overlap was deliberately not measured, because reporting it would summarise pro-data.
- **Provenance from public sources.** `messaging.json` is byte-identical to `<oss>/.agentfactory/messaging.json`. Every agent named in the tracked `startup.json` `watchdog_agents` list (12 names) has a shipped formula in `<oss>/internal/cmd/install_formulas/`. The secret-bearing values are indirections, not credentials:
  - `models.json:7` and `:21`: `"ANTHROPIC_AUTH_TOKEN": "file:.agentfactory/secrets/litellm.key"`
  - `telemetry.json:4`: `"Authorization": "file:..."`

  This is af's own convention (`<oss>/internal/session/session.go:58-62`, `secretRefPrefix = "file:"`). `models.json:42` holds a fixed placeholder string for a local LM server, not a secret. 6.4 holds for these files.
- **Marker classes in the history.** This covers `git log --all -p` across all 9 commits and 4 refs, commit messages included:
  - `ip-addr` in `.agentfactory/telemetry.json`. It is a loopback address (`telemetry.json:2`).
  - `pro-data-ref` in `.gitignore`. This is the ignore rule itself.
  - `abs-path-home` and `tilde-path` in `.designs/2/problem-summary-2.md`. These are on the unpushed local branch only (commit 8feb0ed). They are dev-checkout paths, not production-factory paths.
  - No UUID, no 32-or-more-hex id, no GitHub, Anthropic, AWS or Slack token, no bearer value, no `account`/`org` id key, and no non-noreply email in any patch or message.
- **Commit metadata (outside the patches):**
  - 6 of 9 commits, all of them on `origin/main`, carry one distinct non-noreply author or committer email.
  - The agent identity (`agentfactory-cli`) uses a GitHub noreply address.
  - Two web-UI commits have committer `noreply@github.com`, which is GitHub's own address.

  This is not from pro-data, and 1.5 does not list emails. But it is a marker class that rule 9 treats as private in the export. It cannot be removed without rewriting public history. Any scanner that checks commit metadata has to scope itself to the pushed range, or it will fail on existing `main`.
- **`IMPLREADME.md` and `pro-data/` were never committed.** `git log --all --oneline -- IMPLREADME.md pro-data` prints nothing. `.gitignore:37` (`pro-data/`) and `.gitignore:40` (`IMPLREADME.md`) exclude them.
- **Public issue and PR text** (issue #2, PR #1, bodies and all comments and reviews): one `tilde-path` in issue #2. It is the dev checkout's requirements-file location.
- **GitHub secret scanning:** 0 alerts (count only).

So the S1 risk is not present today. The design still has to stop it arising.

### Why #2: Why can rule 5's "check before every push" not be relied on as written? (S2)

There is no mechanism today, and the obvious one is silently disabled for agents.

1. **No pre-push hook exists anywhere.**
   - `<factory-root>/.git/hooks/` holds only `*.sample` files, including `pre-push.sample`.
   - `<factory-root>/.agentfactory/githooks/` holds `pre-commit` and `prepare-commit-msg` only.
   - `.github/` is absent from `origin/main`, and the GitHub API reports `total_count` 0 workflows.
2. **af moves hook lookup for every agent session.**
   - `<oss>/internal/session/session.go:48-51`: "GIT_CONFIG_* sets core.hooksPath to the af-managed githooks dir for this session".
   - `session.go:709-716` exports `GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0='core.hooksPath' GIT_CONFIG_VALUE_0=<githooks dir>`.
   - `<oss>/internal/cmd/helpers.go:279` returns `config.GitHooksDir(factoryRoot)` unconditionally.
   - In this session the environment holds exactly those variables (`git config --show-scope` reports scope `command`).
   - git-config documents that these variables "will override values in configuration files" (https://git-scm.com/docs/git-config, ENVIRONMENT).
3. **af installs only two hooks there.** `<oss>/internal/cmd/install.go:397` reads `for _, name := range []string{"prepare-commit-msg", "pre-commit"}`. Only `pre-commit` delegates to the repository's own hook. `<oss>/internal/cmd/install_hooks/pre-commit:2-3`: "setting core.hooksPath redirects ALL git hook lookup into the af-managed githooks dir, which would otherwise BYPASS a repo's own .git/hooks/pre-commit". No `pre-push` delegate exists.

   Test result: with the af environment set, git resolves hooks to `.agentfactory/githooks` even when a project `core.hooksPath` is configured (case 4 in Tests). A project pre-push hook is therefore dead code for every agent push.
4. **Client-side hooks are opt-in and can be bypassed.**
   - git-push: "With `--no-verify`, the hook is bypassed completely" (https://git-scm.com/docs/git-push).
   - Hooks live in `$GIT_DIR/hooks` or `core.hooksPath` (https://git-scm.com/docs/githooks), not in the tracked tree. A fresh clone runs no project hook until someone configures it. That a clone does not copy hooks is recalled; the githooks page does not state it.
   - Web-UI commits, REST-API content writes and `gh` PR or issue text never run local hooks at all.
5. **No server-side equivalent exists for this repository.**
   - The GitHub API reports `owner.type` User, `visibility` public, `secret_scanning` enabled, `secret_scanning_push_protection` enabled, `secret_scanning_non_provider_patterns` disabled.
   - Push protection blocks provider, generic, custom and AI-detected secret types (https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection). Anyone with write access can bypass it by giving a reason (same page).
   - Custom patterns are marked unavailable on public repositories without GitHub Secret Protection, and Secret Protection is purchasable only on Team or Enterprise plans (https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security). So account UUIDs, organisation UUIDs and production paths cannot be server-side markers here.
   - Push rulesets "block pushes to a private or internal repository" (https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets). Public repositories are not mentioned.
   - Pre-receive hooks are documented as scripts that "run on the GitHub Enterprise Server appliance" (https://docs.github.com/en/enterprise-server@latest/admin/enforcing-policies/enforcing-policy-with-pre-receive-hooks/about-pre-receive-hooks).
6. **Nothing gates `main`.**
   - `GET /branches/main/protection` returns "Branch not protected", and `GET /rulesets` returns `[]`.
   - The shipped formulas push to the default branch on one path: `<oss>/internal/cmd/install_formulas/rootcause-all.formula.toml:231` and `fable-implement.formula.toml:315`, both `git push origin {{default_branch}}`.
   - A pushed branch of a public repository is public the moment it lands. A CI check after the push detects; it does not prevent.
   - Removal after the fact needs a history rewrite, and copies survive "in any clones or forks", "via their SHA-1 hashes in cached views", and "through any pull requests that reference them" (https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository).

**Root cause:** rule 5 assumes a single client-side gate that runs "before every push". In this factory that gate is overridden for agent sessions, skipped by `--no-verify`, absent in fresh clones, and has no server-side substitute for custom markers on a personal public repository.

### Why #3: Even if the check ran, why would it not enforce rule 4? (S3, scope mismatch)

- Rule 5 checks "a tracked file". Rule 4 forbids copying, quoting or summarising into "a tracked file, a commit message, a pull request or an issue".
- Commit messages and author metadata are not tracked files.
- PR and issue text is created with `gh pr create` or `gh issue create`, which never passes through `git push`. Examples: `rootcause-all.formula.toml:822` and `fable-implement.formula.toml:1292`.
- Requirement 7.7 opens PRs on the agentfactory repository, which is a different public repository where this project's hook does not exist, and "carries its evidence".
- GitHub secret scanning does read issue and PR titles, descriptions and comments (https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning), but only for known secret formats, and only after the text is public.
- Rule 4's "summarised" (figures or prose derived from pro-data) has no marker at all. No string check can detect a paraphrase or a derived count. That part of rule 4 can only be enforced by process: what is allowed into tracked files and where outputs go. It cannot be enforced by a scanner.
- A concrete instance the design must decide (G and 6.1):
  - G says items built from the private repository and the history-check cases in D "are private data … stored under `pro-data/`".
  - 6.1 says the repository holds "the result records … numbers, identifiers and grades".
  - A committed grade for a private item, for example the D check on P20 or P07, is a summary of private data. Results for private items must go to an ignored store, not to the committed records.

### Why #4: Why is "the markers are listed in one tracked file" self-defeating as written? (S4, the paradox)

- **The literal reading publishes what it protects.** The markers are "an account or organization id, or a path inside the production factory". A tracked file that lists them is a commit of an account id, which 1.5 forbids ("no account id"). The two rules contradict each other under the literal reading.
- **Structural classes alone are too noisy to block on.**
  - `<oss>/internal/statusline/testdata/transcript/recorded-real/main_excerpt.jsonl` is an 80-line, already-redacted public fixture of the very kind rule 4 allows. It contains 85 UUID-shaped tokens (55 distinct). `subagent_excerpt.jsonl` contains 64 (40 distinct).
  - These are session, message and request ids, kept on purpose by the redaction rule at `<oss>/internal/statusline/testdata/transcript/README.md:144-150`.
  - The pending analysis artifacts in this worktree (`.analysis/2/*.md`, `.designs/2/*.md`) already match the classes `abs-path-home`, `tilde-path`, `abs-path-other`, `long-hex>=32`, `account/org-id-key` and `bearer/oauth`. None of these hits is a production marker.
  - A rule such as "fail on any UUID" or "fail on any absolute path" would block legitimate fixtures and this project's own documents.
- **The private repository's name is already public.** The OSS tree names it at `<oss>/.github/workflows/test.yml:32` and `<oss>/internal/cmd/install_hooks/pre-commit:4`. It is not useful as a secret marker.
- **Resolution: list digests, not values.**
  - The tracked file lists `HMAC-SHA256(key, value)` digests of the known private values, plus a few narrow class rules.
  - The scanner pulls candidate tokens of each shape out of every scanned text: UUIDs, emails, and every prefix of each absolute path. It hashes each candidate and fails only on a digest match.
  - The test run used a synthetic id: 2 UUID-shaped tokens, 1 digest hit, so only the listed value was flagged.
  - UUIDv4 values carry 122 random bits, so even a public salt makes guessing infeasible. Paths and emails are low-entropy, and a public digest of one can be confirmed by guessing.
  - Either keep the key secret (in `pro-data/` or a local setting, and a GitHub Actions secret for CI), or accept that a guess can be confirmed and document that.
  - Where the key is absent (a fresh clone, a fork PR, a worktree), the digest rules report themselves skipped and the class rules still run. This keeps rule 7 intact.
  - The digest file is generated by a script that reads the values from pro-data or the local login and writes only digests. The script never prints a value.

  Both the scheme and the claim that a UUIDv4 carries 122 random bits come from general knowledge (RFC 9562), not from a check made here.

### Why #5: Can rules 6 and 7 (location setting, absence tolerance) be met? (S5, S6)

Yes. There is one trap.

- `test -e <worktree>/pro-data` reports absent. `pro-data` is present in `<factory-root>`.
- `IMPLREADME.md` is also absent from the worktree, because it is ignored at `.gitignore:40`.
- The Environment section's "use the main checkout's path" is consistent with this.
- **The trap:**
  - `git check-ignore --no-index pro-data` reports not ignored when `pro-data` is not a directory, while `pro-data/README.md` is ignored at `.gitignore:37`.
  - gitignore documents this: "`foo/` will match a directory `foo` … but will not match a regular file or a symbolic link `foo`" (https://git-scm.com/docs/gitignore).
  - The natural worktree workaround, `ln -s <main>/pro-data pro-data`, would be added by `git add -A` as a symlink blob that holds the main checkout's absolute path.
- **Ignore rules do not stop deliberate adds.** `<factory-root>/.git/info/exclude:8` holds `.agentfactory/*`, written by `af install` through `ensureGitExclude` at `<oss>/internal/cmd/install.go:338-341` and `:1609`. Six of those files are tracked anyway, force-added in PR #1. This is exactly the weakness rule 4 states.
- **No build and no tests exist** (`origin/main` holds 9 files), so nothing violates rules 6 or 7 today. Both are design obligations that can be met.

### Why #6: What could leak through rule 4's fixture route? (S7)

- Rule 4 allows fixtures "from eval trials on public repositories after account ids are removed". That is a deny-list.
- Transcripts also carry `cwd`, `gitBranch`, session ids and full conversation text.
- The Environment section and rule 8 put a copy of `pro-data/` inside the container. If trials run in that container, an agent under test can read it, and its transcript, a future fixture, then carries pro-data text.
- The OSS precedent is an allow-list: keep `type`, `usage`, ids and timestamps; drop every `text`, `thinking`, tool payload, `cwd` and `gitBranch` (`<oss>/internal/statusline/testdata/transcript/README.md:144-155`).
- The design should adopt the allow-list, and keep `pro-data/` out of any container or factory that runs trials.

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| Tracked files on `origin/main` | `git ls-tree -r origin/main` | 6 `.agentfactory/*.json`, `.gitignore`, `LICENSE`, `README.md` |
| Config against pro-data | `cmp` and JSON-normalised compare, in place | dispatch/models/startup: differs (at bf413de and 90bdc3d); factory/messaging/telemetry: no counterpart |
| `messaging.json` is the OSS seed | `cmp` with `<oss>/.agentfactory/messaging.json` | identical |
| Tracked agent names ship with OSS | `<oss>/internal/cmd/install_formulas/*.formula.toml` | all 12 `watchdog_agents` present |
| Secrets are indirections | `.agentfactory/models.json:7,21`; `telemetry.json:4`; `<oss>/internal/session/session.go:58-62` | `"file:.agentfactory/secrets/..."`; `secretRefPrefix = "file:"` |
| IMPLREADME and pro-data never committed | `git log --all --oneline -- IMPLREADME.md pro-data` | empty |
| History marker classes | class scan of `git log --all -p` | ip-addr (loopback) in telemetry.json; pro-data-ref in .gitignore; abs-path-home and tilde-path in `.designs/2/problem-summary-2.md` (unpushed) |
| Commit metadata | `git log --all --format=%ae/%ce`, classified | 1 distinct non-noreply address in 6/9 commits, all on `origin/main` |
| Issue and PR text | class scan of issue #2 and PR #1 (bodies, comments, reviews) | 1 tilde-path (dev checkout requirements file) in issue #2 |
| af moves hook lookup | `<oss>/internal/session/session.go:48-51,709-716`; `helpers.go:279` | `GIT_CONFIG_KEY_0='core.hooksPath'`, set for every session |
| af installs two hooks only | `<oss>/internal/cmd/install.go:397` | `[]string{"prepare-commit-msg", "pre-commit"}` |
| Only pre-commit is delegated | `<oss>/internal/cmd/install_hooks/pre-commit:2-3,15-17` | "redirects ALL git hook lookup … would otherwise BYPASS a repo's own .git/hooks/pre-commit" |
| No pre-push installed | `ls <factory-root>/.agentfactory/githooks`, `ls <factory-root>/.git/hooks` | `pre-commit`, `prepare-commit-msg`; only `pre-push.sample` |
| No pre-push in OSS | `grep -rni pre-push <oss>` | only prose "PRE-PUSH RECHECK" in `fable-increment.formula.toml:900,1597` |
| No secret scanner in OSS | `grep -rniE 'gitleaks\|trufflehog\|detect-secrets\|push.protection' <oss>` | no match |
| Formulas push to default branch | `<oss>/internal/cmd/install_formulas/rootcause-all.formula.toml:231`; `fable-implement.formula.toml:315` | `git push origin {{default_branch}}` |
| Formulas open PRs with gh | `rootcause-all.formula.toml:822`; `fable-implement.formula.toml:1292` | `gh pr create --title ...` |
| Repo security settings | `gh api repos/<owner>/agentfactory-evals` (read) | owner User; public; secret_scanning enabled; push_protection enabled; non_provider_patterns disabled |
| No server gate | `gh api .../rulesets`, `.../branches/main/protection`, `.../actions/workflows` | `[]`; "Branch not protected" (404); 0 workflows |
| Secret scanning alerts | `gh api .../secret-scanning/alerts --jq length` | 0 |
| `--no-verify` bypass | https://git-scm.com/docs/git-push | "With `--no-verify`, the hook is bypassed completely." |
| Env config beats files | https://git-scm.com/docs/git-config | GIT_CONFIG_* "will override values in configuration files" |
| Custom patterns unavailable here | https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security | table: custom patterns unavailable on public repos without Secret Protection; purchase needs Team or Enterprise |
| Push rulesets: private and internal only | https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets | "block pushes to a private or internal repository" |
| Branch rulesets on public Free repos | "Managing rulesets" page (search-result summary; not confirmed by a direct fetch) | "available in public repositories with GitHub Free" |
| Pre-receive is GHES | https://docs.github.com/en/enterprise-server@latest/admin/enforcing-policies/enforcing-policy-with-pre-receive-hooks/about-pre-receive-hooks | "run on the GitHub Enterprise Server appliance" |
| Push protection can be bypassed | https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection | "anyone with write access … can bypass push protection by specifying a bypass reason" |
| Secret scanning covers issue and PR text | https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning | issues, PR titles, descriptions and comments; whole history on all branches |
| Leaks persist after a rewrite | https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository | clones, forks, cached SHA views, PR references |
| Email push block covers last commit only | https://docs.github.com/en/account-and-profile/how-tos/email-preferences/blocking-command-line-pushes-that-expose-your-personal-email-address | checks "the most recent commit" author email on command-line pushes |
| `foo/` does not ignore a symlink | https://git-scm.com/docs/gitignore | "will not match a regular file or a symbolic link `foo`" |
| UUID class is noisy | `<oss>/internal/statusline/testdata/transcript/recorded-real/*.jsonl` | 85 and 64 UUID-shaped tokens in redacted public fixtures |
| OSS allow-list redaction precedent | `<oss>/internal/statusline/testdata/transcript/README.md:144-155` | keep structure and usage; drop text, thinking, tool payloads, cwd, gitBranch |
| af writes info/exclude | `<oss>/internal/cmd/install.go:338-341,1609`; `<factory-root>/.git/info/exclude:8` | `.agentfactory/*` (local only; not in a fresh clone) |

## Tests Performed

| Test | Command | Result |
|---|---|---|
| Config identity with pro-data | `git show <rev>:.agentfactory/<f> \| cmp -s - pro-data/factory-config/<f>`, plus a JSON `==` compare | PASS (no copy): 3 differ, 3 no counterpart, at both revisions |
| IMPLREADME and pro-data never committed | `git log --all --oneline -- IMPLREADME.md pro-data` | PASS: empty |
| Marker scan, full history | `git log --all -p --format='@@@COMMIT %h%n%B' \| python3 -I scan.py` (class and file only) | PASS for pro-data markers; 4 benign class hits (listed above) |
| Marker scan, commit metadata | classify `%ae`/`%ce` as noreply or not | 1 non-noreply address in 6 commits on `origin/main` (not pro-data) |
| Marker scan, issue and PR text | `gh api` issues/PRs/comments/reviews piped to the scanner | PASS: 1 dev-checkout tilde path |
| Hook resolution in an agent session | `git -C <worktree> rev-parse --git-path hooks` | `<factory-root>/.agentfactory/githooks` (no pre-push): FAIL for rule 5 |
| Hook resolution without af environment | `env -u GIT_CONFIG_COUNT -u GIT_CONFIG_KEY_0 -u GIT_CONFIG_VALUE_0 git rev-parse --git-path hooks` | `<factory-root>/.git/hooks` (samples only) |
| Project hooksPath against the af environment | `GIT_CONFIG_GLOBAL=<scratch cfg with core.hooksPath>` with and without the af environment | without: project dir; with: af dir wins (scope `command`). The project pre-push is bypassed for agents |
| Server-side gates | `gh api` rulesets, branch protection, workflows, security_and_analysis | none, unprotected, 0, push protection on (token formats only) |
| pro-data in the worktree | `test -e <worktree>/pro-data` | absent (rule 6 premise holds) |
| Ignore covers a non-directory `pro-data` | `git check-ignore -v --no-index pro-data` | NOT ignored (a symlink would be committable) |
| UUID class false-positive rate | `grep -oE <uuid> recorded-real/*.jsonl \| wc -l` | 85 and 64 in redacted public fixtures |
| Digest matching (synthetic id only) | HMAC-SHA256 over UUID-shaped tokens, compared with the listed digest | 2 candidates, 1 hit: only the listed value is flagged |

No build or test suite exists in the repository, so none was run.

## Conclusion

The verdict is **VALIDATED**. These sub-claims hold:
- **S1:** no pro-data material, account or organisation id, token or production path is committed or posted today.
- **S5 and S6:** rules 6 and 7 can be met, and `pro-data/` is absent from worktrees as stated.

These do not hold:
- **S2:** rule 5's gate does not exist. A client-side pre-push hook is bypassed for every af agent session by `core.hooksPath` (`session.go:709-716`, `install.go:397`), skipped by `--no-verify`, and missing from fresh clones. github.com gives a personal public repository no server-side custom-marker block.
- **S3:** rule 5 covers tracked files only, while rule 4 also covers commit messages, PRs and issues. "Summarised" cannot be detected by any marker check.
- **S4:** a literal tracked marker list contradicts 1.5.
- **S7:** the deny-list fixture rule, together with a pro-data copy inside the container, is a leak route.

What the design must do:
1. **Make the check layered, and say plainly that "before every push" is best effort.**
   - (a) One scanner script, tracked, with no extra tools beyond what 1.4 allows.
   - (b) Install it as `pre-push` in two places: in the factory's `.agentfactory/githooks/`, written by the project's container setup after `af install`, and in the host clone's hook path.
   - (c) Put the same scanner in a GitHub Actions workflow on `push` (all branches) and `pull_request`.
   - (d) Add a branch ruleset on `main` that requires that check and a PR, and blocks direct pushes. This needs a one-time operator action; the agent may not toggle settings. Formula paths that push to the default branch are then refused server-side.
   - (e) Keep GitHub secret scanning and push protection on (verified on) for token formats.
   - (f) Optionally, propose upstream that af's githooks also delegate `pre-push`, as `pre-commit:15-17` does for `pre-commit`.
2. **Widen the scope to match rule 4.**
   - Scan the tracked tree at the pushed commit, the commit messages and author or committer emails in the pushed range (not the whole history, which already carries one non-noreply address), and every PR or issue body the project or its loop creates.
   - Route `gh pr create` and `gh issue create` (including 7.7's PRs to agentfactory) through the scanner first.
   - Treat "summarised" as a process rule: only figures already stated in IMPLREADME may appear in tracked files. Results of private items (G, the D history checks) go to the ignored store, never to the committed records.
3. **Express markers without disclosing them.**
   - Write one tracked file (for example `privacy-markers.txt`) of `hmac-sha256:` digests of the known ids and production-path prefixes, plus narrow class rules: token prefixes, private-key headers, non-noreply emails, and absolute paths outside an allow-list.
   - Generate it with a script that reads the values through the pro-data setting and prints none of them.
   - Hold the HMAC key outside the repository (a local setting, and a CI secret). Digest rules skip, and say so, where the key is absent.
   - Ship synthetic-marker tests for the scanner.
4. **Rule 6: use one setting.**
   - An environment variable, for example `AFE_PRO_DATA_DIR`, with no default and no fallback to `./pro-data`, resolved to an absolute path in one module.
   - Add a lint test that fails if any other source file joins `pro-data`.
   - Extend `.gitignore` with `/pro-data` (no trailing slash) so a symlink or file named `pro-data` is ignored too.
5. **Rule 7: tolerate absence.**
   - Tests that need pro-data use one skip helper ("pro-data not configured").
   - CI runs with the setting unset and asserts that the skipped count equals the declared pro-data tests, so no test silently depends on it.
6. **Fixtures (rule 4).**
   - Adopt the OSS allow-list redaction, not "remove account ids".
   - Never mount or copy `pro-data/` into a container or factory that runs trials.
   - Scan each new fixture with the same scanner before it is committed.
