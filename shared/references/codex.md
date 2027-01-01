# Platform card: OpenAI Codex CLI

Last verified: 2027-01-01 (`codex-cli 0.180.0`, local & releases). When a detail matters and may be stale, ask the `platform-researcher` agent to re-check it.

Primary sources:
- developers.openai.com/codex (CLI, `AGENTS.md`, skills, subagents, config, plugins, hooks);
- github.com/openai/codex;
- local `codex-cli 0.180.0` (`codex doctor`, `codex exec --ephemeral --trust --effort low --json`).

## Contents
1. Instructions
2. Skills
3. Custom subagents
4. Sandbox, approvals, and directories
5. Models and providers
6. Plugins, hooks, and MCP
7. Testing
8. Gotchas

## 1. Instructions
- **Project:** `AGENTS.md` and `AGENTS.override.md`. Codex walks from `~/.codex/AGENTS.md` (user global) down through the repository root to the current working directory (`CWD`).
- **Overrides:** at any directory level, `AGENTS.override.md` takes precedence over a sibling `AGENTS.md`.
- **Concatenation & budget:** discovered instruction files concatenate from global/root down to `CWD` up to a default 32 KiB cap (configurable via `project_doc_max_bytes` in `config.toml`), with a 5-minute project instruction loading timeout (v0.177.0+).
- **No YAML frontmatter:** `AGENTS.md` and `AGENTS.override.md` are plain Markdown; do not add YAML frontmatter.

## 2. Skills
- **Locations:**
  - project: `.agents/skills/<id>/SKILL.md` (Codex scans hierarchically from `CWD` up to the repo root);
  - user: `~/.agents/skills/<id>/SKILL.md`;
  - system: `/etc/codex/skills/` (on POSIX) plus bundled system skills.
- **Structure:** one folder per skill containing `SKILL.md` and optional `references/`, `scripts/`, `assets/`.
- **Frontmatter (Agent Skills standard):**

  | Field | Notes |
  |---|---|
  | `name` | required; lowercase kebab-case, matches the folder name, at most 64 chars. |
  | `description` | required; double-quoted, triggers first, near-miss exclusions, at most 1024 chars (aim for <= 500). |
  | `license`, `compatibility`, `metadata` | optional standard metadata fields (`metadata` maps string keys to string values). |

- **Invocation:** progressive disclosure loads `name` and `description` first and reads `SKILL.md` on match, or when explicitly invoked via `$<skill-id>` or `/skills`.
- **Coexistence:** `.agents/skills/` is shared with Antigravity and OpenCode. Place skills there only if they are compatible with every tool that opens the repository, or keep platform-specific variants in another tool's native directory (`.claude/skills/`, `.opencode/skills/`, `.agents/plugins/<p>/`).

## 3. Custom subagents
- **Locations:** standalone `.toml` files (not Markdown):
  - project: `.codex/agents/<name>.toml` (higher precedence);
  - user: `~/.codex/agents/<name>.toml`.
- **Built-ins:** `default`, `worker`, `explorer` (`explorer` is read-only for codebase exploration). Check built-ins before adding custom duplicates.
- **TOML fields:**

  | Key | Required | Values / notes |
  |---|---|---|
  | `name` | yes | unique agent identifier (lowercase letters/digits with `-` or `_`). |
  | `description` | yes | when the parent agent should delegate to this subagent. |
  | `developer_instructions` | yes | system prompt (TOML multi-line string `"""..."""`); keep concise and focused. |
  | `model` | no | model override (e.g. `gpt-6-luna` on Free/Go, or GPT-6.1/6.2 models on Plus/Pro); omit to inherit the parent session model. |
  | `model_reasoning_effort` | no | `"none"`, `"low"`, `"medium"`, `"high"`, `"xhigh"`, `"max"`. |
  | `sandbox_mode` | no | `"read-only"`, `"workspace-write"`, `"danger-full-access"`. Use `"read-only"` for reviewers and researchers. |
  | `nickname_candidates` | no | array of display names for spawned agent threads. |

- **Global `[agents]` settings in `config.toml`:** `enabled`, `max_concurrent_threads_per_session`, `default_subagent_model`, `default_subagent_reasoning_effort`.
- **Delegation:** prompt Codex to spawn the subagent by name (e.g., `"Spawn artifact-reviewer to review ..."`).

## 4. Sandbox, approvals, and directories
- **Sandbox modes (`-s` / `--sandbox`):**
  - `read-only` — read files only; cannot edit workspace files or run mutating commands.
  - `workspace-write` — can edit files inside the working directory (`-C`) and explicit `--add-dir` paths.
  - `danger-full-access` — unrestricted; avoid in automated runs unless externally sandboxed.
- **Approvals & isolation:**
  - `--approve-for-me` routes approvals automatically inside `workspace-write`.
  - `-C <dir>` / `--cd <dir>` sets the working root; `--add-dir <dir>` grants write access to an extra directory (such as a target repo outside `stablehand`).
  - `--worktree` runs the session in a new managed Git worktree.
  - `v0.179.0+` requires separate approval when retrying a sandboxed command without sandbox restrictions, and preserves read-only sandbox restrictions across symlinks.
  - `v0.180.0+` defaults eligible `workspace-write` sessions to automatic approval review (respecting explicit reviewer choices and managed policies), and hardens Linux sandbox enforcement across symlinks and bind mounts.

## 5. Models and providers
- **Authentication (`codex login`):**
  - **ChatGPT account** (Free, Go, Plus, Pro): `v0.177.3`–`v0.178.0` sets **GPT-6.3 Astra** as the default model in the bundled catalog and for eligible consumer/business accounts with no model configured (also on Amazon Bedrock and Google Vertex AI); Free and Go also include `gpt-6-luna` (fast, 1.05M context, \$0.10/\$0.50 per 1M API tokens) within rolling 5-hour and weekly limits (no cloud tasks on Free); Plus and Pro unlock larger GPT-6.1/6.2/6.3 models.
  - **API key / BYOK:** billed separately per token (`OPENAI_API_KEY` or custom `[model_providers.<name>]` in `~/.codex/config.toml`).
- **Custom providers (`config.toml`):** Codex deprecated `wire_api = "chat"` and requires `wire_api = "responses"`. OpenRouter translates to Responses API; DeepSeek provides an official setup script for `config.toml` / `models.json`.
- **Profiles:** `-p <name>` / `--profile <name>` layers `$CODEX_HOME/<name>.config.toml` over the base `config.toml`.
- **Multiple accounts:** set `CODEX_HOME` (e.g. `~/.codex-2`) for separate logins, or use `--profile` for separate provider configurations under one login.

## 6. Plugins, hooks, and MCP
- **Plugins (`codex plugin`):** bundle `skills/`, optional `.mcp.json`, and `hooks/hooks.json` with a `plugin.json` (or `.codex-plugin/plugin.json`) manifest; local/team marketplaces use `.agents/plugins/marketplace.json`. Cloud sessions support `/plugins` search and `@` autocomplete for installed ChatGPT plugins (v0.177.0+), plus a `$` skill picker for uploaded, built-in ChatGPT, and plugin skills (v0.178.0+). Windows users can open Cloud chats via experimental `/agents`, and supported chats support `/goal` + `/persistent` mode with `Tab` mid-turn steering (v0.178.0+).
- **Hooks:** configured via `hooks/hooks.json` for deterministic lifecycle checks; synchronous command and MCP tool hooks (`PreToolUse`) support `onFailure: "block"` (v0.173.0+) to halt tool execution on failure rather than continuing; headless runs enforce hook trust unless `--dangerously-bypass-hook-trust` is passed (v0.177.0 omits hook-controlled shell/patch arguments from model metadata).
- **MCP:** configured in `config.toml` under `[mcp_servers.<name>]` or managed with `codex mcp`. Codex CLI shares MCP connections by default (v0.173.0+, with backwards compatibility for older local MCP servers expecting `initialize`), supports OAuth endpoint autodiscovery from a config server when `config_server.oauth` is omitted, adds `/mcp login` server name autocomplete, restores HTTP MCP tools on subsequent turns after temporary startup failures (v0.179.0+), and tracks long-running MCP tasks to completion with live progress in TUI and `codex exec` (v0.180.0+).
- **Fleet / admin controls:** `features.daemon_updates = false` in managed `requirements.toml` disables scheduled and manual daemon updates (v0.173.0+).

## 7. Testing
- **Headless single run:**
  ```bash
  "" | codex exec --ephemeral --trust --json --sandbox read-only -C "<target-dir>" "<prompt>"
  ```
  - `--ephemeral` avoids persisting session files to disk.
  - `--trust` allows project-local `.codex/` configuration in untrusted directories.
  - Close or pipe empty stdin (`"" | codex.cmd exec ...` in PowerShell, `< /dev/null` on POSIX) so `codex exec` does not block waiting for additional stdin.
  - `--json` streams JSONL events to stdout (`-o <file>` writes the final message to a file). Since `v0.178.0`, **`codex exec --json` reports previously missing tool calls, hook prompts, and subagent activity**, and labels warnings distinctly from errors — enabling direct trigger and delegation checks.
  - `--output-schema <file>` enforces a JSON Schema on the final answer.
  - `--skip-git-repo-check` allows running in scratch directories without `.git`.
  - `--ignore-user-config` skips `$CODEX_HOME/config.toml` for cleaner isolation (auth still comes from `CODEX_HOME`).
  - `--ignore-rules` skips user/project execpolicy `.rules` files.
- **Flags (`v0.180.0+`):** `codex exec` and `codex review` support `--effort <level>`; local runs also support `--verbosity`, `--reasoning-summary`, and direct controls for service tier, approval reviewer, web search, and memory reads.
- **Code review & Cloud tasks:** `codex exec review` runs a non-interactive code review; `codex exec --cloud` and `codex resume --cloud` run and resume Codex Cloud tasks non-interactively (v0.174.0–v0.175.0). `/diff` shows staged, unstaged, and untracked changes across the entire worktree (v0.175.0+).
- **Diagnostics:** `codex doctor` verifies local installation, config, auth, and runtime health.

## 8. Gotchas
- **Windows PowerShell 5.1 shim:** global `pnpm` / `npm` installs create `codex.ps1`, which default Windows PowerShell `ExecutionPolicy` blocks. Run `codex.cmd` or allow local scripts with `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` in Windows PowerShell.
- **Subagents are TOML, not Markdown:** `.codex/agents/*.toml` uses TOML keys (`developer_instructions`, `sandbox_mode`, `model_reasoning_effort`). Markdown files in `.codex/agents/` are ignored.
- **Shared `.agents/skills/` folder:** Codex, Antigravity, and OpenCode all read `.agents/skills/`. Use `tools/install.py codex --scope workspace` carefully when Antigravity or OpenCode also use `.agents/skills/` in the same checkout.
- **Headless stdin & project trust:** `codex exec` reads additional input from stdin and blocks if stdin stays open (pipe `""` in PowerShell or redirect `< /dev/null` on POSIX), and project-local `.codex/` config requires `--trust` in untrusted directories.
- **Deprecated `wire_api = "chat"`:** custom `model_providers` entries must use `wire_api = "responses"`.
