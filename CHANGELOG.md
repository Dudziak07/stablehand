# Changelog

stablehand uses calendar versioning, `YYYY.M.N` (see [contracts/README.md](contracts/README.md#versioning)).

## 2027.1.0

Refreshed all four platform cards, coexistence table, sources, linter rules, contracts, and OpenCode locked-down agents for New Year 2027 releases (`Last verified: 2027-01-01`), and smoke-tested all four upgraded CLIs live.

- **OpenCode (`shared/references/opencode.md`, `tools/lint.py`, `platforms/opencode/`):**
  - refreshed for `v2.7.0` (local & releases): standalone `webfetch` tool replaced by Code Mode `fetch()` (gated by the `webfetch` permission; built-in `explore` allows `execute` by default), new `opencode_api` permission (denied by default on `plan`), `subagent_join` and `compaction_jobs` always on, 10-minute default Code Mode shell timeout, `edit` enforced on `worktree_create` and `external_directory` on `session.create`, and no trailing newline on non-TTY `opencode api` stdout;
  - added `opencode_api` to `OC_ACTIONS` in `tools/lint.py` with unit test coverage, and added `action: opencode_api / resource: "*" / effect: deny` across `artifact-reviewer`, `platform-researcher`, `trigger-probe`, `authoring-agents`, `porting-artifacts`, and the two agent contracts (`version: 2027.1.0`).
- **Google Antigravity (`shared/references/antigravity.md`):**
  - updated checked versions to App `2.43.1`, IDE `2.10.0` (changelog & local), and CLI `agy` `1.6.7` (local & releases): enhanced file viewer, custom theme plugins (`/theme`), Remote Agents on all personal plans, plugin sync, signed bundled Windows ripgrep/Python binaries, `/diff` in `--remote-agent`, `showHeadlessSessions` / `terminalTitle`, `/plugin` hooks review requiring `y`/`Y`, `model.id` and `model.quota_bucket` in status line JSON, unauthenticated `-p` failing fast, `agy conversations clean --hidden --agent` with 10-minute idle guard, `subagent: false` excluded from the 20,000-token customization budget, `hooks.json` path-manifest error hints in `agy plugin validate`, worktree symlink cleanup fix, and default subagent nesting depth reduced from `10` to `5` (`v1.6.4`).
- **Claude Code (`shared/references/claude-code.md`):**
  - refreshed for `2.1.358` (local & changelog): Windows auto mode checks `rm` in Git Bash with implicit targets (`cd out && rm -rf *`) instead of asking or refusing (`v2.1.356`–`v2.1.358`).
- **OpenAI Codex CLI (`shared/references/codex.md`, `shared/references/eval-protocol.md`):**
  - refreshed for `codex-cli 0.180.0` (local & releases): `--effort` flag in `codex exec` and `codex review` (plus local `--verbosity`, `--reasoning-summary`, and reviewer/tier controls), eligible `workspace-write` sessions defaulting to automatic approval review, long-running MCP task tracking, and Linux symlink/bind-mount sandbox hardening.
- **Live CLI smoke verification (2027-01-01):**
  - `agy 1.6.7` (`plugin validate --strict` PASS; negative 0 skill reads, positive read `authoring-skills/SKILL.md`), `claude 2.1.358` (`plugin validate` PASS; negative 0 `Skill` calls, positive invoked `stablehand:authoring-skills`), `opencode v2.7.0` (`deepseek/deepseek-flash`, negative 0 `skill` calls, positive invoked `authoring-skills` with `opencode_api` deny rule active), and `codex-cli 0.180.0` (`--effort low` JSONL negative 0 tool calls, positive read `authoring-skills/SKILL.md`).

## 2026.12.2

Refreshed all four platform cards, linter rules, shared guides, contracts, skills, agents, and READMEs for late-December 2026 releases (`Last verified: 2026-12-22`), and smoke-tested all four upgraded CLIs live.

- **Google Antigravity (`shared/references/antigravity.md`, `tools/lint.py`):**
  - updated checked versions to App `2.42.0`, IDE `2.10.0` (changelog & local), and CLI `agy` `1.6.2` (local & releases): **Gemini Helium** across all plans (`gemini-helium-{low,medium,high,xhigh}`, defaults to `High`, Orchestrator executor), `agy agentview` / `/detach`, `/rewind` in `--remote-agent`, `/plugin` hook review step, `read_file` without `<line>:` prefixes (`1.6.1+`), and optional per-agent Gemini model slugs (`1.6.2+`);
  - aligned active tool names with live docs (`read_file`, `write_file`, `edit_file`, `list_resources`, `read_resource`), removed obsolete `AG_TOOL_ALIASES`, noted verbatim `hooks.json` matcher behavior and fail-open user/workspace `PreToolUse` hooks, and recorded live `agy 1.6.2` verification (`init.tools` still reports Cortex names while `step_update.tool_name` emits `read_file` / `write_file`).
- **Claude Code (`shared/references/claude-code.md`):**
  - refreshed for `2.1.355` (local & changelog): `opus` → **Opus 5.6** (`claude-opus-5-6`) and `sonnet` → **Sonnet 5.6** (`claude-sonnet-5-6`) with `medium` default effort, subagent concurrency cap raised from `20` to `64` (`v2.1.349+`), `CLAUDE_CONFIG_DIR` breaking change (`v2.1.347`), `MEMORY.md` 200-line / 25 KB warning, `Bash(cmd *)` `xargs` boundary, `sandbox.filesystem.ask`, `UserPromptSubmit` attachments, `SubagentStop` + `SubagentHandback`, `bin/` as note in `claude plugin validate --strict`, and `claude -p` exit `1` on skill prompt failure.
- **OpenCode (`shared/references/opencode.md`):**
  - refreshed for `v2.6.7` releases (local `v2.6.6`): **DeepSeek V4.1 Flash (1214)** (`deepseek/deepseek-flash`), native Rust/Rune Desktop rewrite (`v2.6.0`), Markdown/JSON session exports, inline HTML previews, `Persistent` variant, 1 MiB Code Mode `tools.shell` cap, `./gui-experimental` + `plugin.toml`, and `experimental.step` hook.
- **OpenAI Codex CLI (`shared/references/codex.md`):**
  - refreshed for `codex-cli 0.179.0` (local & releases): **GPT-6.3 Astra** default model, `codex exec --json` reporting tool calls, hook prompts, and subagent activity (`v0.178.0+`), `/goal` + `/persistent`, Windows Cloud chats `/agents`, `$` skill picker in Cloud, `/mcp login` autocomplete, and symlink/retry sandbox hardening (`v0.179.0`).
- **Tools, guides, contracts & skills:**
  - updated `tools/lint.py` (active Antigravity file/resource tools, `gemini-*` model slug info `A033`), `tools/tests/test_lint.py` (81 passing tests), `tools/install.py` (removed non-existent `opencode agent list` hints), and `.agents/skills/auditing-stablehand/SKILL.md` (added Codex and `antigravity-cli` releases);
  - added Codex parity and Dec 2026 model calibration across `eval-protocol.md`, `decision-guide.md`, `writing-for-agents.md`, and 8 contracts (`version: 2026.12.2`); switched `upgrading-artifacts` to `@all-platforms` references;
  - harmonized all 4 platforms' skills/agents/READMEs (double-quoted YAML frontmatter, V2 `permissions` and `subagent` fixes, full Codex skill parity including `"" | codex exec --ephemeral --trust --json`).
- **Live CLI smoke verification (2026-12-22):**
  - `agy 1.6.2` (`plugin validate --strict` PASS; negative 0 skill reads, positive read `authoring-skills/SKILL.md`), `claude 2.1.355` (`claude-sonnet-5-6`, `plugin validate` PASS; negative 0 `Skill` calls, positive invoked `stablehand:authoring-skills`), `opencode v2.6.6` (`deepseek/deepseek-flash`, negative 0 `skill` calls, positive invoked `authoring-skills` with closed stdin `"" |`), and `codex-cli 0.179.0` (`doctor` OK; negative 0 tool calls, positive read `authoring-skills/SKILL.md` via JSONL).

## 2026.12.1

Refreshed all four platform cards, coexistence table, sources, and synced copies for mid-December 2026 releases (`Last verified: 2026-12-11`).

- **Google Antigravity (`shared/references/antigravity.md`):**
  - updated checked versions to App `2.39.0`, IDE `2.10.0`, and local CLI `agy` `1.5.27` (`agy login` / `agy logout` with `--status`, OSC 9;4 via `AGY_CLI_OSC94`, Windows CRLF edit fix & `PYTHONUTF8=1`, workflow/file-read security hardening);
  - documented App `2.39.0` local conversation forking, personal Gemini API keys, consolidated `Request Review` permission preset, Agent Plugins 1.1.0 (`hooks.json` & MCP server definitions), OpenTelemetry export, and IDE `2.10.0` Download Logs for Support / `Ctrl+Enter` send option.
- **Claude Code (`shared/references/claude-code.md`):**
  - refreshed for `2.1.345` (`2.1.336`–`2.1.345`): Enterprise Admin Console hooks/status line (`allowedAdminConsoleOrgUUIDs`), `lockedEffortLevel`, `permissions.webFetchAllowRulesSkipAsk`, `sandbox.allowManagedExcludedCommandsOnly`, `mv` confirmation in accept-edits mode, `model` and `context_window.context_window_size` in hook payloads, `async` hook exit code 2 feedback, searchable `/model`, and `/config` auto-compact window row.
- **OpenAI Codex CLI (`shared/references/codex.md`):**
  - refreshed for `codex-cli 0.177.1` (local `0.175.0`): `codex exec --cloud` / `codex resume --cloud`, `/plugins` search and `@` autocomplete in Cloud, 5-minute project instruction loading timeout, full-worktree `/diff`, and omission of hook-controlled shell/patch arguments from model metadata.
- **OpenCode (`shared/references/opencode.md`):**
  - refreshed for `v2.5.1`: cross-directory remote MCP server connection pooling (`pool: false` opt-out), stricter `plugin.use` policy for Git/URL/npm specs, MCP Apps `ui://` resource filtering, OpenAI structured refusal handling, and Windows `.cmd`/`.bat` multiline argument fix.
- **Coexistence & Sources (`shared/references/coexistence.md`, `docs/sources.md`):**
  - updated `Last verified` to `2026-12-11` across all four platforms and added Codex official links to `docs/sources.md`.

## 2026.12.0

Refreshed all four platform cards and synced copies for December 2026 releases (`Last verified: 2026-12-03`).

- **Google Antigravity (`shared/references/antigravity.md`, #28):**
  - updated checked versions to App `2.39.0/2.40.0`, IDE `2.9.0`, and CLI `agy` `1.5.21` (`agy conversations list|clean|compact`, `agy acp` session isolation `-32002`, `/diff` mouse support, Windows cross-drive plugin loading and `file:///` permission fixes);
  - updated CLI model slugs against live `agy models` and the `2026-11-30` rotation (removing `gemini-3.8-flash-*`, `gemini-4-argon-*`, and `gpt-oss-120b-medium`, and noting `customModels` `xhigh`/`max` support).
- **Claude Code (`shared/references/claude-code.md`, #29):**
  - refreshed for `2.1.335`: `/claude-api harness-audit`, `REVIEW.md` support in `/code-review` (`v2.1.333`–`v2.1.334`), `Interrupt` hook event, `claude mcp add --web`, `requiredByOrganization` in `claude plugin list --json`, cloud session `.claude/skills` loading, single-value `--allowedTools`/`--tools` (`v2.1.333`), and ~400K auto-compact window (`v2.1.334+`).
- **OpenAI Codex CLI (`shared/references/codex.md`, #30):**
  - refreshed for `codex-cli 0.173.0`: `onFailure: "block"` on synchronous `PreToolUse` hooks, default shared MCP connections with `initialize` fallback, OAuth endpoint autodiscovery, and `features.daemon_updates = false` in `requirements.toml`.
- **OpenCode (`shared/references/opencode.md`, #31):**
  - refreshed for `v2.4.4`: 10-minute DeepSeek/Gemini HTTP header timeouts and removal of `recommended_api`, `deny`-rule tool visibility and Plan mode compaction fixes, and `event.response` in `session.http.request` plugin hooks.
- **Coexistence (`shared/references/coexistence.md`):**
  - updated `Last verified` to `2026-12-03` across all four platforms.

## 2026.11.2

Added full **OpenAI Codex CLI** platform support with headless evals, refreshed **OpenCode 2.4.2**, **Antigravity App 2.38.0 / CLI 1.5.17**, and **Claude Code 2.1.332**, added macOS CI coverage, and hardened `tools/lint.py` `--json` output.

- **OpenAI Codex CLI platform (`shared/references/codex.md`, `platforms/codex/`, `tools/lint.py`, `tools/install.py`):**
  - added Codex platform card (verified `2026-11-26` on `codex-cli 0.172.0`), coexistence rules (`.agents/skills/`, `.codex/agents/*.toml`, `AGENTS.override.md`), TOML subagent linting (`A050`–`A056`), and `workspace`/`project`/`user` installer support (#23);
  - implemented all 8 skill contracts and 3 TOML agent contracts under `platforms/codex/`, plus a headless eval batch recorded in `platforms/codex/evals/RESULTS.md` (#26).
- **Platform card & linter updates (`shared/references/`, `tools/lint.py`):**
  - refreshed OpenCode for `v2.4.2` (`generate_image`, `generate_video`, `/automation`, Desktop Browser, default TUI) and moved `experimental_image_generate` to `OC_ACTION_V1` (`A049`) (#25);
  - refreshed Antigravity for App `2.38.0` / CLI `1.5.17` (`~/.agents/skills/` discovery) (#17, #18, #24) and Claude Code for `2.1.332` (#16, #20), updating all `Last verified` dates to `2026-11-26`.
- **Tooling, CI & docs (`.github/workflows/ci.yml`, `tools/`, `README.md`):**
  - added `macos-latest` to the CI matrix and `--scope user` install/uninstall tests (#22);
  - added deterministic sorting and unit tests for `tools/lint.py --json` (#21);
  - added terminal demo GIF to `README.md` (#15) and aligned platform READMEs and `platform-researcher` official sources.

## 2026.11.1

Added `upgrading-artifacts` and `.stablehand/manifest.json` lifecycle tracking, plus OpenCode 2.3.2 V2 migration and Gemini 4 authoring updates.

- **New skill `upgrading-artifacts` (`contracts/`, `platforms/*`, `evals/scenarios/upgrade-stale-skill.md`):**
  - audits existing skills, subagents, rules, and instruction files in a target repository against current platform cards and `writing-for-agents.md`;
  - treats missing `.stablehand/manifest.json` or unlisted artifacts as `unknown (legacy)` and audits them without failing;
  - proposes an approval-gated upgrade table (`keep`, `patch`, `rewrite`, `retire`), supporting contract-first rewrites calibrated for newer models with A/B evals;
  - records/updates `.stablehand/manifest.json` across `upgrading-artifacts`, `authoring-skills`, `authoring-agents`, and `writing-project-instructions`.
- **OpenCode 2.3.2 V2 migration (`shared/references/opencode.md`, `platforms/opencode/`, `tools/lint.py`):**
  - migrated OpenCode implementation, example config, and linter rules to V2 `permissions` arrays (`shell`, `subagent`, `edit`), `#variant` model syntax, and DeepSeek V4.1 Flash / V4 Pro IDs.
- **Antigravity 1.5.15 & Gemini 4 writing guide (`shared/references/antigravity.md`, `shared/references/writing-for-agents.md`):**
  - updated App 2.35 / CLI `agy` 1.5.15 details and added Gemini 4 / `agentskills.io` authoring guidance.

## 2026.11.0

Antigravity platform refresh (verified 2026-11-21 against App 2.34.0, IDE 2.8.0 / 2.7.0 local, CLI `agy` 1.5.14 / 1.5.5 local, and Gemini 4 Neon), linter upgrades, and maintainer self-check tooling.

- **Antigravity platform card & implementation (`shared/references/`, `platforms/antigravity/`):**
  - documented `disable-model-invocation: true` for user-invoked skills and `flash_lite` subagent tier (alongside `inherit`, `flash`, `pro`), updating `porting-artifacts` across all three platforms;
  - updated canonical Cortex tool list (`manage_task`, `schedule`, `send_message`, `manage_subagents`, `ask_question`, `generate_image`, `call_mcp_tool`, `run_workflow`, `list_permissions`, `ask_permission`), replaced legacy `command_status` with `manage_task` in `scenario-runner` and `authoring-agents`, and added explicit warnings against copying model-facing aliases (`read_file`, `edit_file`, `write_file`) into agent `tools:`;
  - upgraded `platforms/antigravity/plugin.json` to the official `v1` schema (`https://antigravity.google/schemas/v1/plugin.json`) with bundled `assets/logo.svg`, `displayName`, `suggestedPrompts`, `author`, `homepage`, `repository`, `license`, and `keywords`;
  - switched headless real-loader trigger/delegation commands across `antigravity.md`, `eval-protocol.md`, `targets.md`, skills, and `platforms/antigravity/evals/` to `--output-format stream-json` (NDJSON `step_update` events);
  - refreshed surfaces (`IDE` 2.8.0, IDE extensions, `agy acp`, Python SDK), built-in multi-agent orchestrators (`/run-workflow`, `/swarm`, `/boost`, `/teamwork`), CLI `--add-dir` / `/add-dir`, `SessionStart` hooks, `.gemini/config.json` `personal_customization_dir`, `@[label](path)` vs `@filename` includes, and CLI `auto` mode/sandbox notes;
  - added `antigravity.google/llms.txt` and `.md` page mirror pointers to `platform-researcher` across all three platforms.
- **Linter & tests (`tools/lint.py`, `tools/tests/test_lint.py`):**
  - added Antigravity support for `flash_lite`, `disable-model-invocation`, expanded documented tools, explicit `A031` error hints for model-facing aliases (`read_file`, `edit_file`, `write_file`), `.antigravity-plugin/plugin.json` precedence, and full `v1` `plugin.json` manifest validation (`M003`/`M004`);
  - updated `P002` deprecation wording for legacy workflows and added unit tests covering the new checks and shipped platform cleanliness.
- **Maintainer self-check (`.agents/skills/auditing-stablehand/`):**
  - added a repo-local, cross-platform self-check skill and `scripts/self_check.py` runner verifying sync, tool tests, card freshness, artifact linters, contract parity, version consistency, and native plugin validators.
- **Public release readiness & CI hardening (`SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `.github/`):**
  - added `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, issue/PR templates, and weekly Dependabot updates for GitHub Actions;
  - hardened `.github/workflows/ci.yml` with read-only permissions, concurrency limits, timeouts, SHA-pinned actions, and strict repository self-checks across Linux and Windows.

## 2026.10.1

Fixes from the pre-release reviews on Antigravity and OpenCode.

- **`authoring-skills`:** when the baseline already passes, a skill is kept only on the user's explicit override. The results file and the hand-over then say "kept on user override, no measured gain".
- **`authoring-skills` and `authoring-agents`:** after fixing the reviewer's findings, the reviewer runs once more and its final verdict is recorded.
- **Antigravity:**
  - `agy --add-dir` documented for the CLI workspace;
  - `/skills` and `agy plugin list` do not show workspace plugin skills, so the install hint now points to `agy plugin validate`.
- **OpenCode:**
  - Windows PowerShell blocks the `opencode.ps1` and `pnpm.ps1` shims, so the docs point to `opencode.cmd` or `RemoteSigned`;
  - `opencode run --agent` selects only primary agents;
  - headless runs need a follow-up `--continue` to approve the plan;
  - a results claim about `git status` is corrected.

## 2026.10.0

First release.

- **Seven skills:** `designing-agent-setups`, `authoring-skills`, `authoring-agents`, `writing-project-instructions`, `porting-artifacts`, `evaluating-artifacts`, `validating-artifacts`.
- **Three agents:** `artifact-reviewer`, `scenario-runner`, `platform-researcher`.
- **Three platforms**, each implementing the same contracts:
  - Claude Code, the reference implementation, packaged as a plugin with a marketplace entry;
  - Google Antigravity (App, IDE, `agy` CLI), packaged as a plugin;
  - OpenCode, with DeepSeek model presets.
- **Evaluations.** Shared scenarios and trigger sets, translated per platform. Antigravity and OpenCode ran 3 runs per arm; see `platforms/*/evals/RESULTS.md`.
- **Tools:**
  - `lint.py`: a static linter for skills, agents, rules and instruction files on all three platforms, with cross-platform collision checks and a freshness check for platform cards;
  - `sync.py`: copies shared knowledge into each platform;
  - `install.py`: workspace, project and user scopes, with link or copy and a clean uninstall.
- **Platform findings built in:**
  - OpenCode 1.19 enforces shell restrictions only under the `bash` permission key, so stablehand writes `bash` and `shell` together (lint rule A049);
  - Antigravity's `run_command` requires the target folder to be in the workspace;
  - an unconfined baseline can find stablehand on the host, so such comparisons are reported as inconclusive.
