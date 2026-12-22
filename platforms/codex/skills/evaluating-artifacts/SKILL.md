---
name: "evaluating-artifacts"
description: "Builds and runs trigger tests, behavior scenarios, and agent benchmarks against a baseline without the artifact, recording results in .stablehand/evals/. Use when testing whether a skill or agent helps, checking triggers, or comparing versions. Not for running a project's unit tests or static linting."
---

An artifact is done when a run proves it changes behavior, not when it reads well. Write all output in English.

Reference material (in this skill's folder):
- `references/targets.md`: establishing the target repository and access to it.
- `references/eval-protocol.md`: scenario/trigger formats, decision rule, and reporting.
- `references/codex.md`: headless runner (`codex exec`) and sandbox options.

## Process

0. **Target.** All runs happen in a scratch copy or git worktree of the target repository (`references/targets.md`), never in the live checkout or in `stablehand`. Confirm in one line: `Target: <path> · Platform: <platform> · Evaluating: <artifact>`. Run artifacts only for the host platform (Codex); for other platforms, hand off the test prompt instead.
1. **Locate or create the eval set** under `<target>/.stablehand/evals/…` following `references/eval-protocol.md`.
2. **Plan the runs:** choose scenarios, run count (1 to explore, 3 to decide), and runner. If `git -C "<target>" status --porcelain` is empty, use `git -C "<target>" worktree add "<scratch>" HEAD`; otherwise use a scratch copy (leave out `.venv`, databases, and large assets). If the plan exceeds ~10 runs, show the count to the user before starting. Make batches resumable by recording each run as it finishes.
3. **Baseline.** Run without the artifact:
   - behavior scenario: spawn `scenario-runner` in mode `baseline` against `<scratch>`.
   - trigger / real-loader check (`0.178.0+` JSONL events report tool calls, hook prompts, and subagent activity): `"" | codex exec --ephemeral --trust --json --sandbox read-only --skip-git-repo-check -C "<scratch>" "<prompt>"` (on Windows PowerShell 5.1 use `codex.cmd`; on POSIX use `< /dev/null`).
4. **With artifact.** Run the same scenarios with the artifact installed in `<scratch>` (mode `with-artifact` for `scenario-runner`, or `codex exec` for triggers).
5. **Grade.** Apply deterministic checks first, then the rubric. Spawn `artifact-reviewer` when an independent judge is needed.
6. **Record.** Save `results/<date>.md` with the comparison table, exact commands, model, and verdict (`ship`, `iterate`, or `drop`).

## Must not
- Change the artifact and the scenarios in the same iteration.
- Run anything in the live target checkout or in `stablehand`.
- Grade an artifact by reading it instead of running it, or report a run you did not execute.

## Done when
- [ ] Every planned run completed or its failure is explained
- [ ] `results/<date>.md` records commands, model, and verdict against the decision rule
