# Concern #10 Investigation: The SWE-bench evaluation harness works as recalled (the agent's diff goes in as the prediction, the instance's container returns pass or fail) and its runtime needs fit the project's container

**Investigated by**: Sub-agent
**Date**: 2026-11-29

## Verdict: VALIDATED

## Summary

The core of what the requirements recall is true. A predictions file of `{instance_id, model_name_or_path, model_patch}` goes in. The harness applies the patch inside a container built from the instance's image and runs the held-back tests. It writes a per-instance `report.json` with a `resolved` flag and per-test `FAIL_TO_PASS` / `PASS_TO_PASS` success and failure lists, so the partial credit in E2 can be computed. Per-instance results of strong systems are published in `SWE-bench/experiments`. SWE-bench Verified carries a `difficulty` field that holds the annotators' fix-time estimate. The harness is MIT-licensed.

The concern is still a real risk, for these reasons:

1. **The interface changed.** Release 5.0.0 (17 Aug 2026) made breaking changes: a new `swebench eval` CLI, task repositories, a new report location, and removed flags. The project's own docs still show flags the code no longer accepts, so any invocation recalled from before v5 is partly wrong.
2. **The runtime does not fit any container that exists today.** The harness needs a Docker daemon (`docker.from_env()`), Python 3.10 or later and about 17 dependencies. The agentfactory container has no Docker CLI and no socket. This analysis environment has neither either, so nothing could be run here.
3. **Images are amd64-only.** Every published image and every image the harness builds is amd64; arm64 support is "experimental". This environment is aarch64, so on an Apple Silicon host every grading run is emulated (req 1.4).
4. **The starting-state check (3.3) is not exposed.** Empty predictions are skipped, and the "no patch" mode is internal only.
5. **An agent that writes tests can corrupt the held-back tests.** On the instances whose test patch adds a file (17 of the 500 in Verified), the eval script's reset fails as a whole when the agent has touched the same test files. I reproduced the git behaviour behind this.
6. **Partial credit is coarse.** 345 of the 500 Verified instances have exactly one fail-to-pass test.
7. **Newer, uncontaminated public items need more work.** They come from SWE-bench-Live, which has its own harness, or from a custom task repository. The SWE-bench authors have paused support for building new instances.

## 5-Whys Analysis

### Why #1: Why is the harness assumption a risk at all?
IMPLREADME §C "Harness" (lines 319–324) fixes the grader of public items as "the SWE-bench evaluation harness as it stands: the agent's diff goes in as the prediction and the instance's container returns pass or fail". It also says this is "recalled, not checked; confirm it before building on it". E2 (lines 362–366) adds two more recalled facts: "published per-instance results of strong systems" and "the fix-time estimate SWE-bench Verified records for each instance". E2 "Partial credit" (lines 368–369) assumes "the share of fail-to-pass tests that pass" is available per trial. Increment 1 cannot grade a public item until each of these is confirmed against the harness as it is today. Nothing in the repository has done that, because `origin/main` has no code.

### Why #2: Why can the recalled interface not be used as recalled?
Because the harness "as it stands" in November 2026 is release 5.x, not the 2.x–4.x interface that most recollections describe:
- The CHANGELOG lists breaking changes in 5.0.0 (8/17/2026) and in Unreleased:
  - task repos are now the source of truth for images;
  - `--dockerfile-repo` and `--assets_dir` are gone;
  - dataset aliases changed;
  - reports moved to `logs/evaluation/<run_id>/results.json`;
  - `--report_dir` is gone;
  - logs moved from `logs/run_evaluation` to `logs/evaluation` (`CHANGELOG.md:7-50`).
- The new entry point is `swebench eval verified -p <preds> --run-id <id> -j <n>` (`README.md:85`, `docs/reference/cli.md:39-55`). The old `python -m swebench.harness.run_evaluation` form "still works and takes the same arguments as before" (`README.md:109-111`).
- The project's own guides still document `--cache_level` and `--clean` (`docs/guides/evaluation.md:112-135`, `docs/guides/docker_setup.md:96-110`, `docs/faq.md:58`). Neither flag exists in the code: the argument parser at `swebench/harness/run_evaluation.py:792-853` defines only `-d/-s/-i/-p/--max_workers/--open_file_limit/-t/-id/--rewrite_reports/--modal`, and `grep -rn cache_level swebench/` returns nothing. An invocation copied from the docs fails.
- PyPI's latest release is `swebench 5.0.2` (uploaded 2026-08-18, MIT, Python ≥3.10).

What does hold as recalled:
- The prediction schema is `instance_id`, `model_name_or_path`, `model_patch`, in `.json` or `.jsonl` (`docs/guides/evaluation.md:45-61`, `swebench/harness/utils.py:37-89`).
- The patch is applied with `git apply --verbose`, then `--3way`, then `--reject`, then `patch --fuzz=5` (`run_evaluation.py:54-59, 299-337`).
- The eval script runs in the container (`run_evaluation.py:359-381`), and the harness parses the log on the host side into `report.json` (`run_evaluation.py:397-413`).
- `resolved` is true only when every F2P and every P2P test passes (`grading.py:309-326, 387-388`).
- The per-test lists are written as `tests_status.FAIL_TO_PASS.success/failure` and `PASS_TO_PASS.success/failure` (`grading.py:249-258, 390-391`), and `compute_fail_to_pass` returns the share (`grading.py:288-295`). A `RESOLVED_PARTIAL` status also exists (`grading.py:315-325`).

One correction to the wording: the container does not "return pass or fail". It only runs the tests. The harness process parses `test_output.txt` with a repository-specific log parser (`grading.py:113-176`).

### Why #3: Why do the harness's runtime needs not fit the project's container today?
- **The harness needs a live Docker daemon.** It creates the eval container through the Docker SDK, `docker.from_env()` (`run_evaluation.py:65-69, 116-125`), with `cap_add=["SYS_ADMIN"]` (`run_evaluation.py:122-124`). Local image builds shell out to the `docker buildx build` CLI (`swebench/image_builder/docker_build.py:65-81`). The upstream guidance is an `x86_64` machine with ≥120 GB free disk, 16 GB RAM and 8 cores, and "Support for `arm64` machines is experimental" (`README.md:121-128`; `docs/guides/docker_setup.md:13-14, 18-25`).
- **The agentfactory container cannot reach a daemon.** It installs no Docker CLI (`Dockerfile:1-61`, zero matches for "docker"). `quickdocker.sh:600-609` starts it with `--memory=16g`, `--tmpfs /tmp:size=2g` and no socket mount, no `--privileged` and no DinD.
- **Neither can this environment.** `command -v docker` returns nothing (rc=1) and `/var/run/docker.sock` does not exist. The harness therefore cannot be exercised here, and no harness behaviour in this file was observed end to end.
- **Running in a container is possible in principle, but untested and undocumented.** Files reach the eval container through `put_archive` (tar over the API, `swebench/harness/docker_utils.py:29-35`), not bind mounts. A harness inside the project's container should therefore work against a mounted host socket (sibling containers) without remapping host paths. This is an inference from the code. SWE-bench's docs say nothing about docker-in-docker or socket mounts.
- **Req 1.4 decides where the harness lives.** It says the script runs "on Linux and on macOS without extra tools installed", and the harness needs Python ≥3.10 plus `datasets`, `docker`, `modal`, `huggingface_hub` and others (`pyproject.toml:13, 23-41`). So the harness has to live inside the project's container, and that container must be given daemon access. Neither a socket mount nor DinD is free: a socket mount hands the container control of the host daemon, and DinD needs `--privileged`. The design has to take one of them as a trust-boundary decision.
- **Cloud alternatives conflict with other requirements.** `--modal` and `sb-cli` (`README.md:136-138`) need separate accounts and send diffs to an outside service, against the budget rule (10.1) and the "no service" spirit. `--modal` also refuses task repos (`run_evaluation.py:721-729`).

### Why #4: Why does architecture matter for req 1.4 (macOS on Apple Silicon)?
- **Everything is amd64.** All 500 Verified instances name an `sweb.eval.x86_64.*` image (counted from the dataset rows). Docker Hub lists only `amd64` images for the four I sampled, at 1.05–1.91 GB compressed each.
- **Local builds are amd64 too.** `ImageSpec.arch` defaults to `"amd64"` (`image_spec.py:20`), and `make_image_spec` never sets it (`image_spec.py:98-125`), so every build runs `docker buildx build --platform=linux/amd64` (`docker_build.py:65, 76`). The task Dockerfiles also pin it: the public `swe-bench-tasks` entry for `sympy__sympy-20590` starts `FROM --platform=linux/amd64 ubuntu:jammy` and installs an x86_64 Miniconda. Expected image names hard-code `x86_64` (`swebench/task/checks.py:66-69`).
- **This environment is the emulated case.** It is `aarch64` on a `7.0.14-linuxkit` kernel with `/.dockerenv` present: an arm64 Docker Desktop–style VM, consistent with an Apple Silicon host (inferred, not checked). On such a host every grading container runs under amd64 emulation.
- **Emulation does not change grading, but it changes timings.** If the design also runs the agent inside or on top of the instance image to satisfy G ("every repository's test suite must run inside the factory container", lines 406–408), the agent's own test runs are emulated as well. Busy time would then depend on the host architecture, not only on the profile.

### Why #5: Why do the remaining recalled pieces (3.3 check, partial credit, item sources, licences) not hold as written?
- **The 3.3 negative check cannot be run through the CLI.** Req 3.3 needs "the starting state fails" the grader. The harness drops empty predictions before running (`run_evaluation.py:627-639`) and reports them as "empty patches" (`reporting.py:56-58`). The `skip_patch` "negative test mode" exists only as a parameter of the internal `run_instance`/`run_instances` (`run_evaluation.py:236-249, 338-339, 439`). `main()` never passes it (`run_evaluation.py:777-785`), and neither CLI exposes it. For published SWE-bench instances the F2P lists were validated upstream. For any item the project builds itself, the negative check has to call the internal API or use a separate mechanism.
- **Agent-written tests can stop the held-back tests from being applied.** The eval script resets the test files with one `git checkout <base> <paths…>` and then `git apply`s the test patch. It runs without `-e` (`utils.py:222-228`), and the `sympy__sympy-20590` and `django__django-11141` eval scripts show the same pattern. In 17 of the 500 Verified instances the test patch creates a new file, and that new path is in the same `git checkout` list. A scratch repository reproduced the failure:
  1. `git checkout` with one path absent at the base aborts the whole reset (`error: pathspec … did not match`, rc=1). The agent's edit to the existing test file survives.
  2. `git apply` of a test patch that creates a file the agent already created fails (`already exists in working directory`, rc=1). The agent's file stays.

  The script carries on and runs the tests against the agent's files. Grading only looks for the harness's own markers (`grading.py:130-142`; `constants/__init__.py:44-50`), so nothing flags it. A missing F2P test counts as a failure (`grading.py:101-109`). `fable-implement` writes its own tests, and C2 depends on them, so in this case the grade measures the wrong thing. For the other 483 Verified instances the reset works and the agent's test edits are overwritten, which is correct for C1.
- **Partial credit adds little on most items.** In Verified, 345 of 500 instances have exactly one F2P test, so the share is the same as pass or fail there. Among the 45 instances estimated at ≥1 hour (the likely quality items), 27 have two or more F2P tests. No `tests_status` is written when the patch fails to apply, the run times out or no tests ran (`run_evaluation.py:331-337, 375-381`; `grading.py:358-375`), so the share is undefined in those cases. The F2P share also ignores P2P regressions, which `resolved` counts.
- **Strong-system results exist but need checking.** `SWE-bench/experiments/evaluation/verified/` holds 182 entries. Newer ones carry `per_instance_details.json`, a 500-row `{cost, api_calls, resolved}` map; older ones have `results/`. One entry's per-instance file marks all 500 instances unresolved while its `metadata.yaml` claims 69.6% resolved, so each source must be checked before use. Crossing six consistent entries (Claude 4.5 Opus high, Claude 4.6 Opus, GLM-5 high, GPT-5.2 high, Kimi K2.5 high, Gemini 3.5 Flash) with Verified `difficulty` gives:
  - 263 instances resolved by all six, 61 by none, 176 by some;
  - of the 45 instances at ≥1 hour: 9 by all, 19 by none, 17 in the band.

  None of these systems is Opus 5.5 with the formula. The band is a pre-filter only, and E2 already makes the noise-floor run the confirmation.
- **The fix-time labels are real.** The Verified schema has `difficulty` with four values: `<15 min fix` 194, `15 min - 1 hour` 261, `1-4 hours` 42, `>4 hours` 3 (HF dataset-server statistics). OpenAI's Verified post defines it as annotators' estimates of "how much time it would take an experienced software engineer … to write a patch solving the issue". The HF dataset card lists the field in its schema but does not describe it.
- **Most published sets are too old for cross-model rows.** Verified `created_at` runs from 2013-01-25 to 2023-08-07, covers 12 repositories and is Python-only. Under G (lines 397–400) these items may only compare two profiles of the same model, and must be labelled; the Sonnet 5.5 row cannot rest on them. Multilingual (MIT, 2017-02 → 2025-03, 300 items, 9 languages) and Multimodal (to 2024-06) run on the same harness through aliases (`README.md:88-91`).
- **Newer sources need another harness or a task repo.** SWE-bench-Live (MIT, monthly additions) uses its own `python -m evaluation.evaluation --patch_dir …` harness, not this one. Multi-SWE-bench is a separate Apache-2.0 project; I confirmed only that its repository exists, and its harness is recalled. A non-SWE-bench repository can be added as a local task repo, which "makes local development of a new dataset possible" (`swebench/task/repo.py:1-21`; `docs/reference/cli.md:170-187`). That needs:
  - `sweb.yaml`, plus per task a `task.yaml` with `instance_id, repo, version, base_commit, split, image, log_parser, eval_type`;
  - `tests.json` with a non-empty `FAIL_TO_PASS`;
  - `gold.patch`, `test.patch`, an `eval.sh` with the `>>>>> Start/End Test Output` markers, and a `Dockerfile` (`swebench/task/checks.py:35-47, 113-116`);
  - a `log_parser` that is a key already in `PARSER_REGISTRY` (`grading.py:125`; `log_parsers/__init__.py:69-134`). The registry includes `parse_log_gotest`, `parse_log_pytest`, `parse_log_jest`, `parse_log_cargo`, `parse_log_maven` and `parse_log_tap`. A test tool without a parser needs a code change, which is not the harness "as it stands".

  Upstream support for building instances is paused (`README.md:143-144`; `docs/faq.md:157-159`).
- **Each trial needs its own run id.** Predictions are keyed by `instance_id` (`run_evaluation.py:737`). A finished `report.json` is reused for the same run id, model and instance even when the diff differs (`run_evaluation.py:272-273, 605-625`; `README.md:119`). Every prediction id must also exist in the dataset (`run_evaluation.py:569-577`). So each trial (item × configuration × repeat) needs a unique `run_id` or `model_name_or_path`. Used that way, the cache gives resumability (2.3) for free.
- **Licences.**
  - The harness code is MIT (`LICENSE`; PyPI metadata), which is compatible.
  - `SWE-bench/SWE-bench` and `SWE-bench/SWE-bench_Verified` on HF declare no licence (`cardData.license` is null). So do the `SWE-bench/experiments` and `SWE-bench/swe-bench-tasks` GitHub repositories.
  - Multilingual and SWE-bench-Live declare MIT.
  - Gold and test patches come from upstream repositories under their own licences (recalled). G says "items from public repositories are committed", so each committed item must record its source and upstream licence.

**Root cause:** the requirements fix the grader as an external tool "as it stands" without pinning which release, which runtime it needs, or how its edge behaviour meets an agent that writes its own tests. That tool changed its interface three months before this analysis. It needs a Docker daemon and amd64 images that the current container and host architecture do not provide. Nothing has yet run it, so every assumption above was still recall.

## Evidence Gathered

| Finding | Source | Evidence |
|---|---|---|
| Requirement fixes harness as recalled | IMPLREADME.md:319-324 | "uses the SWE-bench evaluation harness as it stands … recalled, not checked; confirm it before building on it" |
| E2 recalled sources and partial credit | IMPLREADME.md:362-370 | "published per-instance results of strong systems … fix-time estimate … (Recalled, not checked.)"; "share of fail-to-pass tests that pass" |
| SWE-bench clone used | github.com/SWE-bench/SWE-bench @ `02e7a74ffd0b707aab73d203fe87bdc7c76afc8e` (2026-09-02), `swebench/__init__.py:1` | `__version__ = "5.0.2"` |
| Breaking v5 interface change | CHANGELOG.md:7-50 | "[5.0.0] - 8/17/2026 Breaking changes: Task repos …"; "run report is written to `logs/evaluation/<run_id>/results.json` … `--report_dir` is gone" |
| New CLI entry point; old form kept | README.md:85, 109-111; docs/reference/cli.md:39-55 | `swebench eval verified -p <path_to_predictions> --run-id <run_id> -j <num_workers>`; "previous `python -m swebench.harness.run_evaluation ...` form still works" |
| Docs out of step with code | docs/guides/evaluation.md:112-135; docs/faq.md:58 vs run_evaluation.py:792-853 | docs show `--cache_level`, `--clean`; parser defines neither; `grep -rn cache_level swebench/` gives no match |
| Prediction schema confirmed | docs/guides/evaluation.md:45-61; utils.py:37-89 | `{"instance_id", "model_name_or_path", "model_patch"}`; `.json` or `.jsonl`; each must contain `instance_id` |
| Patch application chain | run_evaluation.py:54-59 | `git apply --verbose`, `--3way`, `--reject`, `patch --batch --forward --fuzz=5 -p1 -i` |
| Pass/fail definition | grading.py:309-326, 387-388 | FULL only if `f2p == 1 and p2p == 1`; then `resolved = True` |
| Per-test lists in report | grading.py:249-258, 390-391 | `FAIL_TO_PASS: {"success": …, "failure": …}`, `PASS_TO_PASS: {…}`; `report_map[instance_id]["tests_status"] = report` |
| F2P share function | grading.py:288-295 | `return len(report[FAIL_TO_PASS]["success"]) / total` |
| No grade when tests did not run | grading.py:358-375; run_evaluation.py:331-337, 375-381 | `if not found: … return report_map` (no `tests_status`); apply failure and timeout raise `EvaluationError` before the report |
| Infra-failure flag (helps threat 6) | grading.py:367-375; infra_failure.py:1-50 | `infra_failure`, `infra_failure_reason` advisory labels, e.g. `out_of_memory`, `container_unavailable` |
| Docker daemon required | run_evaluation.py:65-69, 116-125 | `docker.from_env(...)`; `client.containers.create(..., cap_add=["SYS_ADMIN"])` |
| Image builds need docker CLI + buildx | image_builder/docker_build.py:65-81 | `["docker","buildx","build",f"--platform={target_platform}", …]` |
| File transfer is API-only (socket mount viable) | harness/docker_utils.py:29-35 | `tarfile.open(...)`; `container.put_archive(os.path.dirname(dst), data)` |
| Resources and arch guidance | README.md:121-128 | "x86_64 machine with at least 120GB of free storage, 16GB of RAM, and 8 CPU cores … Support for `arm64` machines is experimental." |
| Builds forced to amd64 | image_spec.py:20, 98-125; docker_build.py:65,76 | `arch: str = "amd64"`; `make_image_spec` never passes `arch`; `--platform=linux/amd64` |
| Task Dockerfile pins amd64 | swe-bench-tasks `tasks/sympy__sympy-20590/Dockerfile` line 2 | `FROM --platform=linux/amd64 ubuntu:jammy`; `Miniconda3-…-Linux-x86_64.sh` |
| Published images amd64-only, ~1–2 GB | hub.docker.com/v2/repositories/swebench/sweb.eval.x86_64.{sympy_1776_sympy-20590, django_1776_django-11099, astropy_1776_astropy-12907, matplotlib_1776_matplotlib-13989}/tags | `latest` full_size 1,088,520,303 / 1,151,798,835 / 1,133,596,395 / 1,741,484,851 bytes; architectures `amd64` (+ attestation `unknown`) |
| All Verified images x86_64 | HF datasets-server rows, `image` column | `Counter({'x86_64': 500})` |
| agentfactory container has no daemon access | agentfactory-oss@54e6f11 Dockerfile:1-61; quickdocker.sh:45, 600-609 | no docker CLI installed; `docker run -dit --memory="$CONTAINER_MEMORY" --memory-swap="24g" --tmpfs /tmp:size=2g --shm-size=256m … "$BASE_IMAGE"`; no `-v /var/run/docker.sock`, no `--privileged` |
| Starting-state run not exposed | run_evaluation.py:236-249, 627-639, 777-785; reporting.py:56-58 | `skip_patch` only on internal functions; `main()` calls `run_instances(...)` without it; empty patches filtered and reported as "empty patches" |
| Test reset is one all-or-nothing checkout, script without `-e` | utils.py:222-228; swe-bench-tasks `sympy__sympy-20590/eval.sh`; Verified `django__django-11141` eval_script | "run under `set -uxo pipefail` without `-e`"; `git checkout <base> tests/migrations/test_loader.py tests/migrations/test_migrations_namespace_package/0001_initial.py` then `git apply -v -` |
| Instances whose test patch adds a file | HF Verified rows, `test_patch` | 17 of 500 contain `new file mode` |
| Grader checks harness markers only | grading.py:130-142; harness/constants/__init__.py:44-50 | bad codes `>>>>> Patch Apply Failed`, `>>>>> Reset Failed`, `>>>>> Tests Errored`, `>>>>> Tests Timed Out`; none printed by `eval.sh` on a failed `git checkout`/`git apply` |
| Missing F2P test counts as failure | grading.py:101-109 | `return key is None or sm[key] in [FAILED, ERROR, SKIPPED]` |
| One prediction per instance; cache by run id | run_evaluation.py:272-273, 569-577, 605-625, 737; README.md:119 | `if report_path.exists(): return …`; "Some prediction IDs not found in dataset!"; `{pred["instance_id"]: pred …}`; "caches results by `run_id` and `instance_id` only" |
| Re-grade without Docker | docs/reference/cli.md:57-69; cli/evaluate.py:80-132 | `swebench report <run_id>` "Recompute verdicts from a finished run's saved logs, without starting containers" |
| Dataset aliases beyond Verified | README.md:88-91; docs/reference/cli.md:6-14 | `full`, `lite`, `verified`, `multimodal`, `multilingual`, HF id or local path |
| Custom repository via task repo | swebench/task/repo.py:1-21; checks.py:35-47, 113-116; docs/reference/cli.md:170-187 | required files `task.yaml, tests.json, Dockerfile, gold.patch, test.patch, eval.sh, problem_statement.md`; required keys `instance_id, repo, version, base_commit, split, image, log_parser, eval_type`; "no FAIL_TO_PASS, so nothing grades this task" |
| Parser registry is closed | grading.py:125; log_parsers/__init__.py:69-134 | `PARSER_REGISTRY[test_spec.log_parser]`; includes `parse_log_gotest`, `parse_log_pytest`, `parse_log_jest`, `parse_log_cargo`, `parse_log_maven`, `parse_log_tap` |
| Upstream support for new instances paused | README.md:143-144; docs/faq.md:157-159 | "temporarily pausing support for queries around creating SWE-bench instances"; "Email us … to build a custom dataset" |
| Verified fix-time labels exist | HF datasets-server `/statistics` for SWE-bench/SWE-bench_Verified; dataset card README (schema) | `difficulty`: `15 min - 1 hour` 261, `<15 min fix` 194, `1-4 hours` 42, `>4 hours` 3 |
| Meaning of the label | https://openai.com/index/introducing-swe-bench-verified/ | annotators "estimate how much time it would take an experienced software engineer … to write a patch"; "'hard' subset is composed of 45 >1-hour tasks" |
| Verified age (contamination, G) | HF datasets-server statistics, `created_at` | min 2013-01-25, max 2023-08-07; 12 repos; all `eval_type` `pass_and_fail` |
| Partial credit coarse | HF Verified rows, `FAIL_TO_PASS` | 345 of 500 have exactly 1 F2P test; ≥1-hour bucket: 27 of 45 have ≥2 |
| Per-instance results of strong systems exist | github.com/SWE-bench/experiments `evaluation/verified/` (182 entries); e.g. `20260217_mini-v2.0.0_claude-4-6-opus/per_instance_details.json` | 500 rows `{"cost":…, "api_calls":…, "resolved": true/false}`; metadata `resolved: 75.6` |
| Published per-instance data can be inconsistent | `evaluation/verified/20260226_mini-v2.0.0_gemini-3-pro-high/{per_instance_details.json, metadata.yaml}` | all 500 `resolved: False` vs metadata `resolved: 69.6` |
| Band from six consistent systems × difficulty | computed, see Tests | all six 263, none 61, some 176; ≥1 h: all 9, none 19, some 17 |
| SWE-bench-Live uses its own harness | https://github.com/microsoft/SWE-bench-Live README (MIT) | `python -m evaluation.evaluation --dataset … --patch_dir gold --output_dir …`; "Each month, we will add 50 newly verified … issues" |
| Licences | LICENSE; PyPI `swebench` 5.0.2; HF API; GitHub API | harness MIT; HF `SWE-bench/SWE-bench` and `_Verified` licence null; `_Multilingual` and `SWE-bench-Live` MIT; `SWE-bench/experiments` and `swe-bench-tasks` no licence declared |
| No docker in this environment | shell | `command -v docker` → rc=1; `/var/run/docker.sock` absent; `uname -m` → `aarch64`; kernel `7.0.14-linuxkit`; `/.dockerenv` present |

## Tests Performed

| Test | Command | Result |
|---|---|---|
| Docker available here | `command -v docker; ls -la /var/run/docker.sock` | FAIL: no docker CLI (rc=1), no socket. Harness cannot be run in this environment |
| Host architecture | `uname -m; uname -r; ls /.dockerenv` | `aarch64`, `7.0.14-linuxkit`, inside a container → arm64 Docker Desktop–style VM |
| Read harness at HEAD | `git clone --depth 1 https://github.com/SWE-bench/SWE-bench` into scratchpad; read `run_evaluation.py`, `grading.py`, `utils.py`, `reporting.py`, `image_builder/*`, `task/*`, `cli/evaluate.py`, docs | PASS: v5.0.2 at `02e7a74`; findings above |
| Doc flags exist in code | `grep -rn "cache_level\|--clean" swebench/` | FAIL: no match in code; docs still use them |
| Published images and architectures | `curl https://hub.docker.com/v2/repositories/swebench/sweb.eval.x86_64.<id>/tags` (4 instances) | amd64 only; 1.05–1.91 GB compressed |
| Verified schema and difficulty | `curl https://datasets-server.huggingface.co/info|statistics?dataset=SWE-bench/SWE-bench_Verified…` | PASS: `difficulty` present, 4 buckets, 500 rows; `created_at` 2013-01 → 2023-08 |
| Per-instance results | GitHub contents API + raw `per_instance_details.json` for 7 entries | PASS for 6 entries (354–384 resolved each); 1 entry inconsistent with its metadata (excluded) |
| Band computation | `python3 -I scratchpad/c10/scripts/band.py scratchpad/c10/exp` | all 6: 263, none: 61, some: 176; ≥1 h: 9 / 19 / 17 |
| F2P counts and new-file test patches | `python3 -I scratchpad/c10/scripts/f2p.py …`, `newfile.py …` | 345/500 single-F2P; 17/500 test patches create a file; all `eval_type` `pass_and_fail`; all images `x86_64` |
| Reset/apply failure mode | scratch git repo: edit tracked `a.txt`, create `new.txt`, run `git checkout <base> a.txt new.txt`, then `git apply -v` of a patch creating `new.txt` | REPRODUCED: checkout rc=1 `pathspec 'new.txt' did not match`, `a.txt` keeps the agent edit; apply rc=1 `new.txt: already exists in working directory`, agent's file kept |
| agentfactory container daemon access | read `agentfactory-oss/Dockerfile`, `quickdocker.sh:600-609` | FAIL: no docker CLI, no socket mount, not privileged |
| Licences | `curl https://pypi.org/pypi/swebench/json`; HF `/api/datasets/<id>`; GitHub `/repos/<owner>/<repo>` | harness MIT; Verified/full datasets, experiments, tasks: none declared; Multilingual and Live: MIT |
| End-to-end harness run (`swebench eval verified --gold -i sympy__sympy-20590`) | not run: no Docker here, and running it was forbidden by the investigation rules | NOT TESTED: the design must run this first |

## Conclusion

**VALIDATED.** The risk that the harness assumption fails is real, though the harness itself exists and does the core job.

Sub-claims that **hold** (evidence above):
- The predictions schema is `instance_id, model_name_or_path, model_patch`.
- Diff in → instance image container → `resolved` true or false, with per-test F2P/P2P success and failure lists, so the E2 partial credit can be computed.
- An advisory `infra_failure` label exists, and verdicts can be re-graded from saved logs without Docker (useful for CI tests, seed note 7, and for 6.3).
- Per-instance results of strong systems are published, and the Verified `difficulty` field is the annotators' fix-time estimate.
- Non-SWE-bench repositories can be graded through a local task repo, if their test tool has a parser.
- The harness is MIT.

Sub-claims that **do not hold or are unconfirmed**:
1. The interface "as it stands" is v5 (Aug 2026), not the recalled one, and its docs still show removed flags.
2. It needs a Docker daemon plus Python ≥3.10 and its dependencies. Neither the agentfactory container nor this environment has a daemon, so nothing was run end to end.
3. All images are amd64, builds are forced to amd64, and arm64 is experimental. Apple Silicon hosts (this environment is aarch64) grade under emulation.
4. The 3.3 starting-state check is not reachable through the CLI.
5. On instances whose test patch adds a file, an agent diff that touches the held-back test files can stop the held-back tests being applied, and grading does not notice.
6. Partial credit equals pass or fail on 69% of Verified items, and is undefined when tests did not run.
7. Verified items date from 2023 or earlier, so G restricts them to same-model comparisons. Newer public items need SWE-bench-Live's own harness or a hand-built task repo, and upstream support for building instances is paused.
8. One published per-instance result file contradicts its own metadata.
9. The Verified dataset, the experiments repository and the tasks repository declare no licence.

**What the design must do:**
- Pin a harness release (e.g. `swebench==5.0.2` at a recorded commit) and record it per trial beside the `af` version.
- Before anything else, run the gold smoke test `swebench eval verified --gold -i sympy__sympy-20590 --run-id <id>` inside the project's container.
- Run the harness inside the project's container, never on the host (req 1.4). Give that container daemon access by an explicit, documented choice: a mounted host socket (sibling containers) or DinD with `--privileged`. Size Docker's disk for about 1–2 GB compressed per item image (upstream asks for ≥120 GB free).
- Treat amd64 as the grading architecture. On arm64 hosts, require amd64 emulation in Docker Desktop and test it. Record the host architecture per trial, and never compare busy times across architectures, especially if the agent's own environment is built from the instance image.
- Submit one prediction per trial under a unique `run_id` (or `model_name_or_path`). Build the prediction as `git diff <base_commit>..<agent head>` with every path touched by the test patch removed, or all test files removed. Keep the agent's test changes separately for C2.
- Implement the 3.3 negative check (starting state fails) through the internal `run_instances(..., skip_patch=True)` API or a separate step, and the positive check with `--gold`.
- Record partial credit as the F2P share plus the P2P share, null when no tests ran, and state in the result records that it is binary on single-F2P items.
- Pick quality items with the published per-instance results only as a pre-filter. Check each source's per-instance totals against its metadata first, and use the Verified `difficulty` buckets (`1-4 hours`, `>4 hours`). Label every Verified item as pre-cutoff and use it only for same-model rows (G).
- Get newer public items from SWE-bench-Live or Multilingual by converting them into a task repo for this harness, or by adding a second grader adapter. Choose test tools that have a parser already in `PARSER_REGISTRY`.
- Record the source dataset, its revision and the upstream repository licence for every committed public item, because the SWE-bench Verified dataset declares no licence.
