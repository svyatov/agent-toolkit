# Agent Toolkit

Personal agent toolkit: individually installable skills for Claude Code and Codex.

Each skill is an **individually installable plugin**. Install only what you need for a given project.

## Structure

- **`plugins/<name>/`**: a self-contained plugin. Contains `.claude-plugin/plugin.json` and `skills/<name>/SKILL.md`, plus `references/` and `sources.json` where the skill has them.
- **`.claude-plugin/marketplace.json`**: Claude Code catalog that exposes every plugin in the repo.
- **`.agents/plugins/marketplace.json`**: Codex catalog with the same plugins.

## Claude Code Plugin Installation

Add the marketplace once:

```bash
claude plugin marketplace add svyatov/agent-toolkit
```

Then install any skill on its own:

```bash
claude plugin install astro@svyatov-agent-toolkit
claude plugin install prior-art@svyatov-agent-toolkit
claude plugin install generate-favicon@svyatov-agent-toolkit
```

## Codex Plugin Installation

Add the marketplace once:

```bash
codex plugin marketplace add svyatov/agent-toolkit
```

Then install any skill on its own:

```bash
codex plugin add astro@svyatov-agent-toolkit
codex plugin add prior-art@svyatov-agent-toolkit
codex plugin add generate-favicon@svyatov-agent-toolkit
```

## Migrating from `leo-toolkit`

The marketplace was previously named `leo-toolkit`. If you added it under that name, nothing breaks: both harnesses keep the marketplace registered under the name you added it with, so `claude plugin marketplace update leo-toolkit`, `codex plugin marketplace upgrade leo-toolkit`, `<skill>@leo-toolkit` installs, and plugin updates keep working. To switch to the new name, re-add the marketplace and reinstall your skills:

```bash
# Claude Code
claude plugin marketplace remove leo-toolkit
claude plugin marketplace add svyatov/agent-toolkit
claude plugin install <skill>@svyatov-agent-toolkit  # repeat for each skill you had

# Codex
codex plugin marketplace remove leo-toolkit
codex plugin marketplace add svyatov/agent-toolkit
codex plugin add <skill>@svyatov-agent-toolkit  # repeat for each skill you had
```

If you previously installed the bundled `leo` plugin in Claude Code, it no longer exists (the Codex catalog never shipped it). Switch to per-skill installs:

```bash
claude plugin uninstall leo@leo-toolkit
claude plugin marketplace update leo-toolkit
claude plugin install <skill>@leo-toolkit  # repeat for each skill you want
```

Your existing `leo:` skill invocations (e.g., `leo:refactor`) become `<skill>:<skill>` (e.g., `refactor:refactor`), or the bare `<skill>` name when unambiguous.

## Skills

`orchestrate`, `refactor`, `improve-architecture`, `improve-tests`, `jury`, and `dependency-vetting` moved to [SuperMatt](https://github.com/svyatov/supermatt). Install them from there.

### Delivery

| Skill | Description | Install |
|-------|-------------|---------|
| `adopt-release` | Adopt a new release of a library, runtime, or tool: read every change since the version this project is on, match each one against what the project uses, and list what must change, what to adopt, and what to watch. | `claude plugin install adopt-release@svyatov-agent-toolkit`<br>`codex plugin add adopt-release@svyatov-agent-toolkit` |
| `atomic-commits` | Commit early and often in atomic increments: separate refactor, feature, and cleanup work, keep PRs near 200 lines, and get a hook nudge when the diff grows past that. | `claude plugin install atomic-commits@svyatov-agent-toolkit`<br>`codex plugin add atomic-commits@svyatov-agent-toolkit` |
| `cut-release` | Cut a release from the Unreleased changelog section: version bump, release branch, PR, squash merge, tag, GitHub release. | `claude plugin install cut-release@svyatov-agent-toolkit`<br>`codex plugin add cut-release@svyatov-agent-toolkit` |
| `dependabot-review` | Review Dependabot PRs for breaking changes, codebase impact, and merge readiness: one PR by URL, or an audit of every open one with a triage table. | `claude plugin install dependabot-review@svyatov-agent-toolkit`<br>`codex plugin add dependabot-review@svyatov-agent-toolkit` |
| `generate-dockerfile` | Generate optimized, multi-stage Dockerfiles. | `claude plugin install generate-dockerfile@svyatov-agent-toolkit`<br>`codex plugin add generate-dockerfile@svyatov-agent-toolkit` |
| `lefthook` | Propose lefthook git hooks for a repository from its linters, CI checks, and git history: secret scanning, staged-file fixers, pre-push checks, and commit message rules, each approved and proven before it lands. | `claude plugin install lefthook@svyatov-agent-toolkit`<br>`codex plugin add lefthook@svyatov-agent-toolkit` |
| `report-upstream` | Take a bug found in a third-party dependency upstream: locate the repo, check for an existing report, reproduce, follow its contributing rules, draft the issue or PR for confirmation. | `claude plugin install report-upstream@svyatov-agent-toolkit`<br>`codex plugin add report-upstream@svyatov-agent-toolkit` |
| `shortcuts` | Short slash commands for the git, pull request, CI, docs, and dependency loop, and for a question the agent asked: /c, /cp, /cb, /cbp, /cpr, /cprw, /p, /m, /lm, /lmp, /clmp, /wm, /ci, /fci, /prd, /cl, /fa, /docs, /rule, /lint, /deps, /ww. | `claude plugin install shortcuts@svyatov-agent-toolkit`<br>`codex plugin add shortcuts@svyatov-agent-toolkit` |

Use `/lm` to squash merge the current branch into local `main`, or `/lm <branch>` to select a local branch. It commits the result on `main`, keeps the source branch, and makes no network calls.

Use `/lmp` to synchronize `main`, squash merge the current branch, and push `main`. It keeps the source branch and supports linked worktrees. It stops if local `main` contains unpublished commits.

Use `/clmp [message hint]` to commit changes on the current branch, then run the same merge and push procedure. It stops on `main`, detached HEAD, or a failed commit.

### Code and design

| Skill | Description | Install |
|-------|-------------|---------|
| `grill-me` | Stress-test any plan, design, or idea through relentless interviewing: domain-agnostic. | `claude plugin install grill-me@svyatov-agent-toolkit`<br>`codex plugin add grill-me@svyatov-agent-toolkit` |
| `polya` | Learn to solve a problem with George Pólya's four-step method, guided questions, and checked reasoning. | `claude plugin install polya@svyatov-agent-toolkit`<br>`codex plugin add polya@svyatov-agent-toolkit` |
| `prior-art` | Check arXiv prior art before designing non-trivial architecture, algorithms, or protocols. | `claude plugin install prior-art@svyatov-agent-toolkit`<br>`codex plugin add prior-art@svyatov-agent-toolkit` |

Use `/polya <problem>` in Claude Code or `$polya <problem>` in Codex for guided problem solving, one question at a time.

### Web

| Skill | Description | Install |
|-------|-------------|---------|
| `astro` | Build with the Astro web framework (v6 and v7): islands, content collections, actions, SSR, view transitions. | `claude plugin install astro@svyatov-agent-toolkit`<br>`codex plugin add astro@svyatov-agent-toolkit` |
| `browser-compat` | Audit frontend code for 50 cross-browser bugs and mobile compatibility pitfalls. | `claude plugin install browser-compat@svyatov-agent-toolkit`<br>`codex plugin add browser-compat@svyatov-agent-toolkit` |
| `browser-qa` | Check a web page, or the pages this branch changed, in a real browser at mobile, tablet, and desktop widths, and report what is off. | `claude plugin install browser-qa@svyatov-agent-toolkit`<br>`codex plugin add browser-qa@svyatov-agent-toolkit` |
| `generate-favicon` | Generate a minimal favicon set from SVG: ICO, SVG with dark mode, Apple Touch Icon, PWA icons, manifest. | `claude plugin install generate-favicon@svyatov-agent-toolkit`<br>`codex plugin add generate-favicon@svyatov-agent-toolkit` |
| `llms-visibility` | Make websites, docs, and blogs readable to LLMs and AI agents with accessible HTML, crawl access, and linked discovery files. | `claude plugin install llms-visibility@svyatov-agent-toolkit`<br>`codex plugin add llms-visibility@svyatov-agent-toolkit` |

### Skills and marketplace

| Skill | Description | Install |
|-------|-------------|---------|
| `debrief-skill` | Debrief a skill's recent runs from the session transcripts, find the errors, retries, corrections, and dead ends the skill caused, and propose the edits that make the next run smooth. | `claude plugin install debrief-skill@svyatov-agent-toolkit`<br>`codex plugin add debrief-skill@svyatov-agent-toolkit` |
| `import-skill` | Import skills from GitHub repos (copy or merge). | `claude plugin install import-skill@svyatov-agent-toolkit`<br>`codex plugin add import-skill@svyatov-agent-toolkit` |
| `verify-marketplace` | Verify plugin marketplaces and plugins for Claude Code, Codex, Cursor IDE and CLI, OMP, and Antigravity against live official guidance: catalogs, manifests, layout, installation, and updates. | `claude plugin install verify-marketplace@svyatov-agent-toolkit`<br>`codex plugin add verify-marketplace@svyatov-agent-toolkit` |
| `verify-skill` | Verify skills against saved Agent Skills and host guidance, with live link and upstream checks. Self-checks and --refresh update the guidance. | `claude plugin install verify-skill@svyatov-agent-toolkit`<br>`codex plugin add verify-skill@svyatov-agent-toolkit` |

### Writing

| Skill | Description | Install |
|-------|-------------|---------|
| `humanizer` | Remove signs of AI-generated writing from voiced prose: blog posts, essays, announcements. | `claude plugin install humanizer@svyatov-agent-toolkit`<br>`codex plugin add humanizer@svyatov-agent-toolkit` |

## Development

Git hooks run through [lefthook](https://lefthook.dev): a secret scan, plugin validation, a whitespace check, and a Conventional Commits check on the message. Install them once per clone:

```sh
# with Homebrew
brew install lefthook betterleaks

# or with mise
mise use -g lefthook betterleaks

lefthook install
```

## License

MIT
