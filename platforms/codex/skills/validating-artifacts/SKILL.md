---
name: "validating-artifacts"
description: "Runs static checks on skills, agents, rules, and instruction files with the bundled linter, including cross-platform collisions and card freshness. Use when validating an artifact, debugging why a skill or agent does not load, checking a project's setup, or before committing. Not for behavior evals or linting application source code."
---

Run static checks with the bundled linter (`scripts/lint.py` inside this skill's folder, synced from `tools/lint.py`) and fix every error. Write all output in English.

Reference material (in this skill's folder):
- `references/coexistence.md`: cross-platform loading paths and collision rules.
- `references/codex.md`: OpenAI Codex CLI fields, paths, and limits.

## Process

1. **Choose the mode:**
   - single skill or agent: `uv run "<skill-dir>/scripts/lint.py" --platform <platform> <path>` (`codex`, `claude-code`, `antigravity`, or `opencode`)
   - whole project (auto-detects platforms and checks collisions): `uv run "<skill-dir>/scripts/lint.py" --project "<target>"`
   - platform cards freshness: `uv run "<skill-dir>/scripts/lint.py" --cards "<cards-dir>" --strict`
   Add `--json` for structured output, or `--strict` to fail on warnings as well as errors.
2. **Run** the command (or with Python >= 3.11 and PyYAML installed if `uv` is unavailable).
3. **Fix** every error. Common codes:

   | Code | Meaning | Fix |
   |---|---|---|
   | S002 / A001 | Frontmatter missing or invalid YAML | Close `---` block; double-quote strings containing `: ` |
   | S005 | Name does not match folder | Rename folder or `name` field |
   | S020 | Linked reference or script missing | Create file or fix relative path |
   | A050–A056 | Invalid Codex TOML agent syntax or field | Fix TOML and check `references/codex.md` section 3 |
   | A031 | Unknown Antigravity tool name | Use a tool from `antigravity.md` section 5 |
   | A049 | Deprecated OpenCode V1 action name | Use V2 `shell`, `subagent`, `edit`, `generate_image` |
   | P003 | Duplicate skill ID in OpenCode | Rename one or set `OPENCODE_DISABLE_CLAUDE_CODE_SKILLS=1` |
   | I003 / I004 | Frontmatter in `AGENTS.md`/`AGENTS.override.md`, or missing `@AGENTS.md` in `CLAUDE.md` | Remove frontmatter or add `@AGENTS.md` |

   Fix each warning or explain why it is accepted. To suppress a justified finding in one file, add `<!-- stablehand-lint: ignore CODE -->`.
4. **Re-run** until the linter exits 0 (or `--strict` exits 0 when requested).

## Must not
- Edit the vendored `scripts/lint.py` copy; changes belong in `tools/lint.py` in the stablehand repo.
- Silence findings by deleting content without understanding them.

## Done when
- [ ] The linter exits 0 (or exits 0 with `--strict` when requested)
- [ ] Every accepted warning has a one-line justification in the reply
