# Antigravity guidance

Refreshed: 2026-12-06

Use for Antigravity (App, CLI, and IDE) discovery, axis B host parity, and native Antigravity capability checks. Rules summarize the linked sources; blockquotes are exact excerpts. Surface-specific or CLI-release qualifications are labeled separately. Audit policies are labeled separately from documented behavior. Discovery index checked: https://antigravity.google/llms.txt.

## Discovery, scan depth, and precedence

Source: https://antigravity.google/docs/customization-discovery.md

> Antigravity scans each customization folder one level deep.

> Manifests add to the standard folders; they don’t replace them.

> In the Antigravity CLI, skills in `~/.gemini/antigravity-cli/skills/` and `~/.gemini/skills/` take priority over all of these, and manifest `exclude` lists don’t hide them.

Workspace discovery checks `<dir>/.agents/skills/<name>/SKILL.md` (and legacy `.agent/`, `_agents/`, `_agent/`) from the workspace folder up to the repository root; it does not search subfolders below the workspace folder. Each folder is scanned one level deep; nested skills require a `skills.json` manifest (`entries`, `inherits`, `include_only`, `exclude`, no wildcards, no `~` expansion). Personal skills live in `~/.gemini/config/skills/` (shared by App, CLI, and IDE) and `~/.agents/skills/` (lower priority than `~/.gemini`). The CLI also reads `~/.gemini/antigravity-cli/skills/` and `~/.gemini/skills/` (not read by App); standalone IDE also reads legacy `~/.gemini/antigravity/skills/`.

Precedence for same-name skills: repo personal folder (`.gemini/config.json` `personal_customization_dir`) > workspace (including manifests) > `~/.gemini/config/` (including personal manifests) > `~/.agents/skills/` > built-in skills; in CLI, `~/.gemini/antigravity-cli/skills/` and `~/.gemini/skills/` outrank all of these. Plugin skills live in `.agents/plugins/<plugin>/skills/` or `~/.gemini/config/plugins/<plugin>/skills/` (plus additive `plugin.json` `skills` paths) and are namespaced `<plugin>:<skill>`.

Source: https://antigravity.google/docs/changelog.md — CLI v1.5.16 (2026-11-24)

> Added discovery of user-global skills in `~/.agents/skills`, so cross-tool Agent Skills appear in `/skills`, `/` autocomplete, and agent turns, with skills in `~/.gemini` taking precedence on name collisions.

Source: https://antigravity.google/docs/skills.md

> Skills installed only on your local machine aren’t available in remote sessions.

Remote Agents load repository `.agents/skills` from attached GitHub repositories and personal skills uploaded in Customizations > Skills. In the CLI, run `/skills reload` or start a new conversation after adding or editing skills to refresh `/skills` and slash commands.

## Frontmatter, invocation, and budgets

Source: https://antigravity.google/docs/skills.md

> Whenever you define a skill, the CLI **automatically converts it into a slash command** inside the interactive TUI.

> When Antigravity parses and inlines a skill body directly (for example, for preloaded skills), it truncates the Markdown body after YAML frontmatter at 24,000 bytes from the bottom, keeping the top of the file. Plugin validation also warns when a `SKILL.md` body exceeds 24,000 bytes.

> All active skills share a 20,000-token customization budget with custom subagents, workflows, and MCP tools

Standalone skills require `description` (`name` defaults to the parent folder name if omitted). Plugin skills require both `name` (1–64 chars, lowercase kebab-case matching the parent directory) and `description` (1–1,024 chars). Skills are automatically exposed as `/<name>` slash commands. For model-facing descriptions, Antigravity recommends third-person phrasing, concise wording (to avoid eviction under the shared 20,000-token budget, where largest items drop descriptions first), and brief negative triggers (`"Don't use for..."`).

Runtime size bounds: on-demand reads return at most 800 lines or 45 KiB (`46,080` bytes) per read; preloaded bodies truncate at 24 KB (`24,000` bytes), and `agy plugin validate` warns above 24,000 bytes. Keep essential steps and constraints within these limits and move deep material into `references/` or `scripts/`.

Source: https://antigravity.google/docs/build-plugins.md

> When `true`, prevents automatic model invocation so the skill runs only when invoked explicitly via `/<name>`. Defaults to `false`.

`disable-model-invocation: true` disables autonomous invocation while keeping explicit `/<name>` invocation. `license` and `compatibility` are documented optional fields. Audit policy: undocumented behavior for Claude `allowed-tools`, `user-invocable`, or Codex `agents/openai.yaml` is **Not checked** on Antigravity; do not prescribe Codex YAML or Claude-only tool-grant semantics as Antigravity requirements. When a skill targets both Antigravity and Claude Code, `disable-model-invocation: true` governs both; Codex still requires `agents/openai.yaml`.

## Native Antigravity features, tools, and CLI

Source: https://antigravity.google/docs/subagents.md

> The parent agent calls the `invoke_subagent` tool to spawn a new concurrent session with a dedicated role and initial prompt:

> **Nesting depth limit**: A maximum nesting depth of **10 levels** (layers of subagents beneath the primary agent) is strictly enforced to prevent runaway recursion or resource exhaustion.

Source: https://antigravity.google/docs/dynamic-workflows.md

> With **Dynamic Workflows**, the agent writes and runs a short Python script that coordinates many agents for you.

Source: https://antigravity.google/docs/cli/reference.md

> **`/skills`** | Tools & Tasks | — | Browse loaded local and global Agent Skills. Run `/skills reload` to reload skills from disk.

Source: https://antigravity.google/docs/cli/headless.md

> Since `v1.5.7`, if `agentMode` isn’t set, `agy -p` runs in `auto` mode where `auto` mode is available, and in `default` mode otherwise; pass `--mode` or set `agentMode` to pin a mode in CI pipelines.

Native Antigravity capabilities to consider on Antigravity targets (grade fits at Consider unless a hand-rolled version misbehaves):

- **Built-in tools**: `read_file`, `edit_file`, `write_file`, `run_command`, `manage_task`, `search_web`, `ask_question`, `invoke_subagent`, `define_subagent`, `manage_subagents`, `send_message`, `run_workflow`, `schedule`, `update_steps`. Do not prescribe Claude-only tool names (`Glob`, `Grep`, `AskUserQuestion`, `EnterPlanMode`) on Antigravity targets.
- **Parallel work**: `invoke_subagent` (built-in `research`, `self`, `browser`, or custom agents in `.agents/agents/` / `~/.gemini/config/agents/` / plugin `agents/`; workspace modes `inherit`, `branch`, `share`); `run_workflow` (`/run-workflow`) for scripted fan-outs (`agent`, `parallel`, `pipeline`, `phase`, JSON Schema results). `/swarm` is user-invoked only; do not tell a skill to start a swarm unprompted.
- **Hooks**: `hooks.json` at customization root (`.agents/hooks.json`, `~/.gemini/config/hooks.json`) or directly at `<plugin-root>/hooks.json` (native plugins do not stage `hooks/hooks.json`). Named hook keys, grouped `{matcher, hooks}` for `PreToolUse`/`PostToolUse`, flat handler arrays for `SessionStart`/`PreInvocation`/`PostInvocation`/`Stop`, `type: "command"` only, fail-open on non-zero exit (block via exit 0 + `{"decision": "deny"}`).
- **CLI inspection and boundaries**: `agy plugin validate [--strict] [--json]` checks native and portable plugins without installing or executing target code; `agy plugin list --json` and `agy agents` inspect installed state only. `agy -p` / `--print` headless mode is not read-only.

## Package boundaries and validator

Source: https://antigravity.google/docs/build-plugins.md

> `agy plugin validate` reads your plugin with the same loader Antigravity uses and groups findings by severity:

> Neither `agy plugin install` nor the Antigravity Marketplace packaging pipeline blocks on `--strict` warnings for shadowed or other-tool files.

Source: https://antigravity.google/docs/changelog.md

> Fixed `/plugin`, `agy plugin list`, `agy plugin enable`, and `agy plugin install` listing the wrong skills, subagents, MCP servers, and hooks for plugins whose `plugin.json` declares an Agent Plugins `$schema`

Classify native Antigravity plugins (`.antigravity-plugin/plugin.json`, root `plugin.json`, or `.gemini-plugin/plugin.json`), portable Agent Plugins (root `plugin.json` declaring an `agent-plugins.org` `$schema`), and Claude Code plugins (`.claude-plugin/plugin.json` only, which `agy plugin install` / `agy plugin import claude` converts rather than loading natively as-is). In multi-tool repositories, run `agy plugin validate` without `--strict` or filter known other-tool files via `--json`; treat validator output as evidence and confirm each rule against fetched or saved documentation.
