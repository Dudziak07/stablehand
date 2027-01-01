# Platform card: Claude Code

Last verified: 2027-01-01 against Claude Code 2.1.358 (local & changelog). Formats change often. When a detail matters and may be stale, ask the `platform-researcher` agent to re-check it.

Primary sources: code.claude.com/docs/en/{skills, sub-agents, memory, hooks, mcp, settings-reference, plugins/manifest-reference, plugins/marketplace-reference, plugin-evals, agent-teams, model-config}; github.com/anthropics/claude-code/blob/main/CHANGELOG.md.

## Contents
0. Working on another repository
1. Instructions
2. Skills
3. Subagents
4. Tools and model tiers
5. Hooks
6. Plugins and distribution
7. Testing
8. Gotchas

## 0. Working on another repository
- To read and write a repo outside the working directory, run `/add-dir <path>` in the session, or start with `claude --add-dir <path>`. Use absolute paths.
- Its `.claude/skills` and `.claude/agents` load only in sessions started inside it. For trigger and delegation tests, run `cd "<target>" && claude -p …`.

## 1. Instructions
- **Project:** `CLAUDE.md` (repo root and every parent), `.claude/CLAUDE.md`, and `CLAUDE.local.md` for personal, gitignored notes.
- **User:** `~/.claude/CLAUDE.md`.
- **Imports:** `@path/to/file.md`, nested at most 4 hops.
- **Path-scoped rules:** `.claude/rules/*.md`, with an optional `paths:` frontmatter list of globs.
- **AGENTS.md** is read natively since v2.1.277, as `AGENTS.md` and `.claude/AGENTS.md` in the working directory and its parents. It is read **only when** that directory has no `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md`.
  - To load both, start CLAUDE.md with `@AGENTS.md`. This works on every version and never loads the file twice.
  - Alternative: choose "claude-md-and-agents-md" under /config → Project instructions.
  - `~/.claude/CLAUDE.md`, managed CLAUDE.md and `.claude/rules/` do not count for this check.
- **Audit:** `/doctor prompt-audit [path]` (v2.1.283) audits instructions, rules, skills, commands, agents and output styles for patterns written for older models. It uses the bundled `/claude-api` skill, so it is unavailable when that skill is disabled.
- **Harness audit & `REVIEW.md`:** `/claude-api harness-audit` (v2.1.335) inspects agent harness code written for older models (loop limits, context management, reminders) and proposes diff fixes. Local `/code-review` respects `REVIEW.md` on the default branch (v2.1.333) and in parent folders above changed files (v2.1.334).
- **Managed settings, memory, & permissions (v2.1.336–v2.1.358):** Enterprise Admin Console can push hooks and a status line (`allowedAdminConsoleOrgUUIDs` enforces Admin Console settings); `lockedEffortLevel` locks effort globally (v2.1.340); `permissions.webFetchAllowRulesSkipAsk` and `sandbox.allowManagedExcludedCommandsOnly` added (v2.1.345). Accept-edits mode prompts before `mv` commands (v2.1.340; unattended/scheduled runs require an explicit rule such as `Bash(mv *)`). Setting `CLAUDE_CONFIG_DIR` stops personal `~/.claude/CLAUDE.md` from auto-loading unless explicitly imported (breaking, v2.1.347). Auto memory lost strict instruction status (v2.1.348) and now emits a startup warning and `/status` line when `MEMORY.md` exceeds its 200-line / 25 KB load limit (v2.1.354). `/eval-builder` (beta, v2.1.347) tests `/code-review` against past PRs; `/code-review` hides minor nits by default on Opus 5.5/Fable (v2.1.348). `Bash(cmd *)` allow rules no longer cover commands piped through `xargs` (v2.1.347). Sandbox updates: macOS `sandbox.allowNewRepositories`, Linux invokes system `bwrap`/`socat` (`sandbox.bwrapPath`/`socatPath`), and the Claude Code binary is kept read-only on macOS/Linux (v2.1.346); `sandbox.filesystem.ask` added (v2.1.354). On Windows, auto mode checks `rm` in Git Bash whose target is not written out (e.g. `cd out && rm -rf *`) instead of asking or refusing (`v2.1.358`; `v2.1.356`–`v2.1.357` bug fixes).

## 2. Skills

**Locations**, highest precedence first:
1. managed
2. `~/.claude/skills/<name>/SKILL.md`
3. `.claude/skills/<name>/SKILL.md`
4. nested `<subdir>/.claude/skills/`
5. plugin `skills/`

Also loaded: `--add-dir` directories (same-named skills get a prefixed name since v2.1.309) and claude.ai synced skills in `~/.claude/skills/synced/`. The names `synced` and `anthropic-skills` are reserved, and so is `computer-use` on Macs with computer use on (v2.1.332, changelog). A skill named `ship`, `ship-local` or `steward` does not load where the bundled `/ship` exists. Claude Code does **not** read `.agents/skills/`.

**Skills from MCP servers** (beta, v2.1.332; the docs say v2.1.331+): a server that implements the MCP Skills extension serves skills named `<server>:<skill>`. For these, Claude Code ignores `allowed-tools`, `disallowed-tools`, `hooks`, `model`, `effort`, `context`, `agent`, `background`, `shell`, `paths` and `metadata`, does not run `!` commands or attach `@` files, and leaves `${CLAUDE_PROJECT_DIR}` and `${CLAUDE_SESSION_ID}` unsubstituted. Permission rules target `Skill(mcp__<server>__*)` or `Skill(<server>:<skill>)`. Source: docs `skills`, `mcp`.

**Frontmatter.** Unknown keys are ignored silently. Booleans also accept yes/no/on/off/1/0.

| Field | Meaning |
|---|---|
| `name` | Optional. Defaults to the folder name. Use `[a-z0-9-]`, ≤ 64 chars, equal to the folder. `<`, `>` and bidi characters are refused. |
| `description` | What the skill does and when to use it. The listing shows `description` + `when_to_use` truncated at **1,536 chars**. |
| `when_to_use` | Extra trigger text (Claude-only; other platforms ignore it). |
| `argument-hint`, `arguments` | Shown or parsed for `/name args`. |
| `disable-model-invocation` | `true` = only the user can run it (use for side effects). |
| `user-invocable` | `false` = hidden from the `/` menu; the model can still load it. |
| `allowed-tools` | **Pre-approves** tools for the invoking turn, e.g. `Bash(uv run *)`. It does not restrict tools. Scheduled tasks and `/loop` ask before running a skill that has it (v2.1.325). |
| `disallowed-tools` | Removes tools for the invoking turn. |
| `model`, `effort` | Model override and effort (`low`…`max`, incl. `xhigh`) for the skill's turn. Since v2.1.330 a non-fork skill's `model` no longer moves subagents or compaction off the session model. |
| `context: fork` + `agent` | Runs the skill in a forked subagent context. In the background by default since v2.1.218; set `background: false` to wait. |
| `hooks` | Hooks scoped to the skill. |
| `paths` | Globs: auto-load only when matching files are involved. |
| `shell` | `bash` or `powershell`, for `!command` injections. |
| `license`, `compatibility`, `metadata` | Agent Skills standard fields. `compatibility` ≤ 500 chars. |
| `display-name`, `default-enabled`, `fallback` | Listing and enablement controls (v2.1.186; missing from the docs table as of 2.1.332). |

Outside Claude Code (claude.ai upload, Skills API) only `name`, `description`, `license`, `compatibility`, `metadata` and `allowed-tools` are accepted; other keys are errors there.

**Substitutions in the skill body:**
- `$ARGUMENTS`, `$ARGUMENTS[N]`, `$N`, `$name` (escape with `\$`);
- `${CLAUDE_SKILL_DIR}`, `${CLAUDE_PLUGIN_ROOT}`, `${CLAUDE_PLUGIN_DATA}`, `${CLAUDE_PROJECT_DIR}`, `${CLAUDE_SESSION_ID}`, `${CLAUDE_EFFORT}`;
- `!command` for preprocessing. `PreToolUse` hooks do not see these commands; a `PreSkillShellCommand` hook can block them (§5).

**Invocation:**
- The model loads skills with the `Skill` tool. Naming another skill in prose does not reliably load it, so write "Use the Skill tool to load `<plugin>:<name>`".
- The user runs `/name`, or `/plugin:name` for plugin skills.
- `/skills` lists skills, `/reload-skills` and `/reload-plugins` reload them, `/skill-doctor` shows unused skills and their context cost, and `/status` lists broken skill, agent and command files (v2.1.327).

**Size:** keep SKILL.md under 500 lines. Put references one level deep, and give any file over 100 lines a table of contents. After compaction, loaded skills are re-attached up to 5,000 tokens each and 25,000 in total.

## 3. Subagents

**Locations**, highest precedence first:
1. managed
2. `--agents '<json>'`
3. `.claude/agents/` (scanned recursively; the closest file wins)
4. `~/.claude/agents/`
5. plugin `agents/`

The name comes from the `name` field. Subfolders in plugin agents become part of the ID (`plugin:folder:name`). A *new* `.claude/agents/` directory needs a session restart.

**Frontmatter.** Only `name` and `description` are required. Unknown keys are ignored (keys are case-sensitive camelCase). A file is skipped silently when its YAML is invalid, the opening `---` is not on line 1, or `description` is missing. Duplicate names in one directory load a single file; `/doctor` reports them.

| Field | Values / notes |
|---|---|
| `name` | ≤ 256 chars, no `:`, must not start with `-`. Use kebab-case. |
| `description` | The delegation trigger. "Use proactively when …" encourages automatic delegation. |
| `tools` / `disallowedTools` | Comma string or YAML list of **bare tool names** (plus `mcp__server__*`). Omitting `tools` inherits everything. Specifiers do **not** narrow access: `Bash(git diff *)` in `tools` does not limit commands, and in `disallowedTools` it removes the whole tool. To allow only some commands, give `Bash` plus a frontmatter `PreToolUse` hook that exits 2 for anything else. This works for project/user agents only, and only in a trusted folder; plugin agents ignore hooks. Alternatively use `permissions.deny` in settings, which applies to the whole session. `disallowedTools` applies first; if `tools` then resolves to nothing, the agent fails to launch. `Skill` is not valid in `tools` (use `skills`). |
| `model` | `inherit` (default), `haiku`, `sonnet`, `opus`, `fable`, or a full model ID. Resolution: per-call `model` (aliases only) → frontmatter → `CLAUDE_CODE_SUBAGENT_MODEL` → parent. |
| `permissionMode` | `default`, `acceptEdits`, `auto`, `dontAsk`, `bypassPermissions`, `plan` (`manual` is an alias for `default`). A parent in `bypassPermissions`, `acceptEdits` or `auto` overrides it. |
| `maxTurns` | Integer. When reached, the result is marked partial. |
| `skills` | Skills preloaded in full at start, at most 32. Teammates in agent teams don't get them. |
| `mcpServers`, `hooks` | Per-agent servers and hooks. **Ignored for plugin agents**, as are `permissionMode` and `initialPrompt`. |
| `memory` | `user`, `project` or `local`: a persistent memory folder (`~/.claude/agent-memory/<name>/`, `.claude/agent-memory/<name>/`, `.claude/agent-memory-local/<name>/`). |
| `background` | `true` runs the agent in the background. |
| `effort` | `low`, `medium`, `high`, `xhigh`, `max`. |
| `isolation` | `worktree`: a temporary git worktree, removed if unchanged. |
| `color` | `red`, `blue`, `green`, `yellow`, `purple`, `orange`, `pink`, `cyan`. |
| `initialPrompt` | First turn, auto-submitted when used as the main agent. |
| `omitClaudeMd` | Skip CLAUDE.md files (v2.1.271). |
| `autoCompactWindow` | 100000–1000000 (v2.1.296). |
| `experimental` | `{cacheTtl: 5m \| 1h}` (v2.1.248). |

**Body:** the system prompt. The agent starts with no conversation history and returns only its final message.

**Delegation:**
- The main agent delegates via the `Agent` tool (shown as `Task` in some SDK messages), either automatically from `description` or explicitly with `@"name (agent)"`.
- Per-call parameters include `isolation: "worktree"`, `effort`, and `run_in_background`.
- Resume a finished agent with `SendMessage`.
- Built-ins: `Explore` (read-only), `Plan`, `general-purpose`, `claude` (catch-all), `statusline-setup`, `claude-code-guide`, `web-fetch`.
- Background subagents (the default) get a reduced tool set: file tools, `Bash`, `Skill`, `SendMessage` and a few others.
- Limits:
  - concurrency is capped at **64** (32 on machines with ≤ 4 GB RAM, `v2.1.349+`; override with `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`);
  - nesting depth defaults to 3 (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`). Still never design an orchestrator as a subagent.
- Agent teams stay experimental (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`). While on, a subagent Claude names launches as a teammate and ignores its `skills`; teams don't nest.

**Main-thread agent:** `claude --agent <name>`, or `"agent": "<name>"` in settings. The agent's prompt replaces the default system prompt.

**Creating agents:** the `/agents` wizard was removed in v2.1.198. Write files directly (this is what `authoring-agents` does).

## 4. Tools and model tiers

**Common tool names** (non-exhaustive):
- files and search: `Read`, `Write`, `Edit`, `NotebookEdit`, `Glob`, `Grep`;
- shell: `Bash`, `PowerShell` (Windows);
- web: `WebFetch`, `WebSearch`;
- agents and skills: `Agent`, `Skill`, `SendMessage`;
- other: `AskUserQuestion`, `TodoWrite`, and MCP tools named `mcp__<server>__<tool>`.

**Permission patterns:** `Bash(git diff *)`, `Read(./docs/**)`, `Agent(Explore)`.

| Abstract tier | Claude value |
|---|---|
| same as caller | `inherit` |
| fast / cheap | `haiku` |
| balanced | `sonnet` |
| strongest | `opus` (or `fable` where available) |

On the Anthropic API (`2.1.354+`), `opus` → **Opus 5.6** (`claude-opus-5-6`, 1M context, \$4/\$20 per Mtok), `sonnet` → **Sonnet 5.6** (`claude-sonnet-5-6`, 1M context, \$2/\$10 per Mtok), `haiku` → Haiku 5.5, `fable` → Fable 5.2 (v2.1.321). Effort starts at `medium` on Opus 5.6 and Sonnet 5.6 (saved 5.5 effort or auto-compact settings do not carry over). Most Bedrock/Vertex/Foundry regions moved to 5.6 (Enterprise is opt-in; Bedrock Sonnet 5.6 turns to-do tools off unless `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`).

**Running on DeepSeek:**
- Set `ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic`, `ANTHROPIC_AUTH_TOKEN`, and the `ANTHROPIC_DEFAULT_{OPUS,SONNET,HAIKU}_MODEL` variables.
- DeepSeek maps `claude-opus*` to V4 Pro and any other `claude*` name to Flash; other unknown names return HTTP 400. Use tier aliases in agent files and avoid full IDs.
- Set the variables per process (a launcher script), never globally.
- Unknown model names containing `sonnet` or `haiku` get the shorter system prompt (v2.1.312, v2.1.330). Set `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0` to keep the full one.

## 5. Hooks
- Configure hooks in `settings.json` under `hooks` (user, project or local), in a plugin's `hooks/hooks.json`, or in skill and agent frontmatter.
- Events include (as of 2.1.345; see docs `hooks`):
  - tool events: `PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PostToolBatch`, `PermissionRequest`, `PermissionDenied`;
  - skill events: `PreSkillShellCommand` (v2.1.332) runs before a skill's `!command` injection, with matchers `Bash` or `PowerShell`. Exit 2 blocks the command and the skill loads without its output. A settings file that names it opens a warning dialog at every interactive start on v2.1.331 and older, so require 2.1.332 first (`requiredMinimumVersion`);
  - session and prompt events: `SessionStart`, `SessionEnd`, `Setup`, `UserPromptSubmit`, `UserPromptExpansion`, `Notification`;
  - stop and subagent events: `Stop`, `StopFailure`, `Interrupt` (v2.1.335 — fires when a turn is interrupted, indicating whether stopped by a user, another session, or the system), `SubagentStart`, `SubagentStop`;
  - other: `PreCompact`, `PostCompact`, `InstructionsLoaded`, `ConfigChange`, `CwdChanged`, `FileChanged`, `PreModelSwitch`, `PostModelSwitch`, plus agent-team events (`TeammateIdle`, `TaskCreated`, `TaskCompleted`).
- Prompt hooks accept model aliases in `model` (v2.1.330). Tool, permission, and `Stop` hooks also receive `model` and `context_window.context_window_size` (v2.1.345), and `async` background hooks that exit with code `2` surface their message to Claude (v2.1.345). `UserPromptSubmit` hooks receive image file paths and document attachments (v2.1.348). `SubagentStop` hooks can block subagents reporting via `SubagentHandback` (`last_assistant_message`).
- Use hooks for deterministic must-happen behavior, such as formatting after an edit or blocking a command.

## 6. Plugins and distribution

**Layout:**
```
.claude-plugin/plugin.json
skills/
agents/
hooks/hooks.json
.mcp.json
bin/        (added to the Bash PATH)
settings.json
```
A `CLAUDE.md` at the plugin root is **not** loaded.

**A plugin folder under `.claude/skills/`:** a folder in `<project>/.claude/skills/` that contains `.claude-plugin/plugin.json` loads as a whole plugin named `<name>@skills-dir` once the folder is trusted. Its skills appear as `/<name>:<skill>` and its agents as `<name>:<agent>`. This is how `install.py --scope workspace` wires stablehand. Source: observed on Claude Code 2.1.306 in an end-to-end run. As of 2.1.330 the marketplace reference documents `skills-dir` as the reserved marketplace for these plugins. `strictKnownMarketplaces` without a `{"source": "skills-dir"}` entry, or `strictPluginOnlyCustomization`, stops them loading.

**plugin.json:**
- Only `name` is required. Common fields: `version`, `description`, `author`, `homepage`, `repository`, `license`, `keywords`, `displayName`, `defaultEnabled`, `dependencies`, `optionalDependencies` (v2.1.331: installed with the plugin but can be disabled or uninstalled separately; changelog only, not in the manifest reference as of 2.1.332), `userConfig`, and component path overrides. Newer: `engines["claude-code"]` semver range (v2.1.323; clients v2.0.15–v2.1.75 reject a manifest that has it) and `network.hosts` (v2.1.328).
- `skills` adds to the default folder (and accepts `"."`), while `agents`, `commands`, `workflows` and `outputStyles` replace it. `agents` takes `.md` files, not directories. `hooks`, `mcpServers` and `lspServers` merge with the defaults.
- Paths must start with `./` and stay inside the plugin root.
- The plugin-level `agent` setting is deprecated and warns (v2.1.323).

**marketplace.json** (at `.claude-plugin/marketplace.json`):
- Required: `name`, `owner.name`, and `plugins[]`, each with `name` + `source`.
- A `source` can be a relative path, `github`, `url`, `git-subdir`, `npm`, `archive` or `command`.
- Version resolution order: `version` in plugin.json → `version` in the marketplace entry → the git SHA.
- A source `ref` may be a full commit SHA (v2.1.324); older clients can't load it.

**Names:**
- Plugin and marketplace names use `[A-Za-z0-9._-]`.
- Plugin names may not start with `claude-`, `anthropic-`, `anthropics-` or `cc-plugin-`, be `claude`, `anthropic`, `anthropics`, `claude-code` or `claude-mods`, or put `official` beside `claude` or `anthropic`; `claude plugin validate` reports these as errors. The whole word `claude`, `anthropic` or `anthropics` elsewhere in a name warns.
- Reserved marketplace names include the official Anthropic ones (`claude-plugins-official`, `claude-code-plugins`, `agent-skills`, … unless sourced from `github.com/anthropics/`), look-alikes and other spellings of them, `inline`, `builtin`, `skills-dir`, `synced`, `claude-plugin-test`, JavaScript object member names (`constructor`, `toString`, …) and `claudeai-*`. `npm`, `github` and similar are allowed again since v2.1.323.

**Commands:**
- Install: `claude plugin marketplace add <owner/repo | path>` → `claude plugin install <plugin>@<marketplace>`.
- Develop: `claude --plugin-dir <path>`.
- Check: `claude plugin validate <path> [--strict]`. It also checks MCP entries, unsafe paths and links (v2.1.325), and TypeScript hooks (v2.1.323), reports files in `bin/` as a note rather than a warning so `--strict` passes (v2.1.346), and warns on a root `CLAUDE.md`. Unknown top-level keys are stripped with a warning.
- Scaffold: `claude plugin init <name>`.
- Release: `claude plugin tag`.
- Cloud, MCP & org metadata (v2.1.335–v2.1.354): cloud sessions can load plugins and mods from `.claude/skills`, `claude plugin list --json` includes `requiredByOrganization`, `claude mcp add --web` adds a remote HTTPS MCP server as a claude.ai connector (paid plans), `claude mcp get` redacts secret headers/env values as `[REDACTED]` (v2.1.346), built-in **Claude Platform** plugin and MCP server event subscriptions beta added (v2.1.349), and local file transfers to connectors added (v2.1.354).

**Marketplace auto-update:** set `"autoUpdate"` on an `extraKnownMarketplaces` entry. When it is omitted, official Anthropic marketplaces auto-update and third-party ones do not. Announced in v2.1.331 for a release on or after 2026-11-30: marketplaces in *managed* `extraKnownMarketplaces` will auto-update by default (opt out with `"autoUpdate": false`). This is not yet in 2.1.332 or the settings reference.

## 7. Testing

**Trigger check.** Run headless and look for a `Skill` (or `Agent`) tool call with the artifact's name:
```
claude -p "<prompt>" --output-format stream-json --verbose --max-turns 3
```
Notes on headless runs:
- **Max turns.** When `--max-turns` is reached, the CLI exits **1** and reports `subtype: error_max_turns`. For a trigger test that is expected, not a failure.
- **`--allowed-tools` / `--disallowed-tools`.** Both are variadic. Pass each permission rule as its **own argument**, e.g. `--allowed-tools Read "Bash(git diff *)"`, and keep the flag last. A single comma-joined string breaks on the spaces inside patterns, so those tools get denied. (Note: in v2.1.333+, `--allowedTools` and `--tools` take a single combined value such as `"Read,Edit,Write"`.)
- **Approval prompts.** Headless runs cannot ask for approval. Any tool call that would need it is denied, so pre-approve exactly what the artifact needs.
- **Headless reliability (`v2.1.346`–`v2.1.349`).** `claude -p` exits `1` (not `0`) when a skill or custom command fails to build its prompt (`v2.1.346`); command timeouts over 10 minutes are no longer cut short (`v2.1.346`); `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP` restores a corrupted `~/.claude.json` instead of exiting (`v2.1.348`); `claude -p --output-format json` includes `earlier_results` when background workflows spawn secondary turns (`v2.1.349`).

**`claude plugin eval`** (v2.1.269+):
- **Suite layout:** suites live in the plugin's `evals/<case>/prompt.md` (frontmatter `max_turns`, `timeout_seconds`, `allowed_tools`, `model`, `tags`, `runs`; the body is the prompt) or `case.yaml`, plus `graders/*.md`.
- **Graders:** `regex`, `tool_used`, `tool_order`, `file_exists`, `llm`, `baseline`; each takes optional `weight` and `arm`. A `tool_used: Skill` grader is not scored (`scored: false`).
- **Runs:** by default a case runs with and without the plugin and reports the delta; `--ablation none` runs only the with-plugin arm. `--runs` defaults to 3.
- **Useful flags:** `--case`, `--tag`, `-j/--concurrency` (1–8), `--model`, `--judge-model`, `--threshold` (default 1.0), `--max-cost-usd` (exit 2 when stopped early), `--scaffold`, `--json [path]`, `--output-dir`, `--keep-temp`, `--no-publish`.
- **Tool grants:** grant write tools with `--allow-tools Write Edit`.
- **Windows:** granting Bash or PowerShell requires the OS sandbox, which native Windows lacks, so use WSL2 for those cases.

**Other tools:**
- The skill-creator plugin, if installed, has its own `evals/evals.json` format. It is not compatible with `claude plugin eval`.
- Isolated behavior runs: `scenario-runner` working in a git worktree of the target repo. The Agent tool's `isolation: "worktree"` only clones the *current* repository.

## 8. Gotchas
- A file with invalid frontmatter YAML is skipped silently. Run the validator after every edit.
- Use `allowed-tools` to pre-approve tools and `disallowed-tools` to remove them; the names don't make this obvious.
- Plugin agents ignore `hooks`, `mcpServers` and `permissionMode`.
- Skills in `.agents/skills/` are invisible to Claude Code.
- A long `description` + `when_to_use` is truncated at 1,536 chars in the listing. Put triggers first.
- Startup warns when all custom agent descriptions together exceed 15,000 tokens. Keep agent descriptions short.
- Since v2.1.319, with the Bash sandbox on, skills in folders below the start folder load only after you start or `/cd` there. Since v2.1.325, `.claude/skills` inside a `--plugin-dir` plugin no longer loads from a session started above it.
- Startup warns when an `--allowedTools`, `--disallowedTools` or `--tools` entry is not a complete rule (v2.1.326).
- In v2.1.334+, the auto-compact threshold shifted to ~400K tokens on most 1M-context models (configurable in `/config` and `--autocompact`), and `/model` provides search for >25 models while hiding retired models (v2.1.336).
