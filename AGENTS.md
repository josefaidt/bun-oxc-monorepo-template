# AGENTS.md

Guidance for coding agents working in this repository. `CLAUDE.md` is a symlink to this file, so Claude Code, Codex, and anything else reading `AGENTS.md` all get the same instructions. Edit this file, never the symlink.

This file holds what every session needs before it picks a skill, plus pointers. A rule that matters for one kind of task goes in the skill or document that governs that task.

`README.md` is the human-facing entry point. When onboarding someone, point them at it and `bun run setup`, since `scripts/setup.sh` is the single source of truth for what a checkout needs.

## What this is

A starting point for TypeScript monorepos on Bun, with oxfmt, type-aware oxlint, Vitest, Conventional Commits, and Claude Code hooks that run the checks on each turn. When a project starts from it, replace this paragraph with what that project is and who it is for.

## Skills

The skills are Claude Code plugins from the `josefaidt-skills` marketplace in [josefaidt/skills](https://github.com/josefaidt/skills), which `.claude/settings.json` declares along with the plugins this repository uses. Settings don't install a plugin, so each person installs them once:

```sh
claude plugin marketplace add josefaidt/skills
claude plugin install all@josefaidt-skills --scope project
```

`all` installs every plugin in the marketplace, including the upstream `impeccable`, `emil-kowalski`, and `okf` plugins.

Load the matching skill before starting the work it covers.

| Skill | Load when |
| :-- | :-- |
| `typescript:writing-typescript` | Writing or reviewing any TypeScript |
| `typescript:new-typescript-package` | Adding a workspace package or app |
| `typescript:monorepo` | Deciding where code belongs, or adding or upgrading a dependency |
| `typescript:styling-ui` | Styling any UI, or writing a test that finds an element |
| `writing:writing-prose` | Writing any prose, such as a README, a skill, an issue, or a pull request body |
| `writing:writing-tests` | Writing, fixing, or reviewing a test |
| `design:domain-modeling` | Naming or renaming a domain concept, or editing `GLOSSARY.md` or an ADR |
| `review:planning-features` | Planning a feature, from an idea through its RFC and design to its tasks |
| `review:coding-standards` | Adding, changing, or retiring a rule in `CODING_STANDARDS.md` |
| `review:reviewing-behavior` | Checking an RFC's behavior or a PRD before the maintainer reads it |
| `review:reviewing-code` | Reviewing a diff or pull request |
| `review:reviewing-design` | Reviewing a design document before cutting tasks from it |
| `answering:answering-with-sources` | Answering a question whose answer depends on docs, specs, or code |
| `issues:working-with-issues` | Addressing, filing, editing, closing, or auditing an issue |
| `issues:opening-pull-requests` | Opening a pull request, pushing to one, fixing its CI, answering its review, or resolving conflicts |
| `issues:coordinating-sessions` | Running a milestone's issues across several sessions |
| `deploys:deploying-with-alchemy` | Changing how the repository deploys to Cloudflare with Alchemy |
| `learn-mcp-apps:learn-mcp-apps` | Building or debugging an MCP App |
| `okf:okf-open-knowledge-format` | Validating the docs bundle, or converting existing docs to OKF |
| `impeccable:impeccable` | Designing, polishing, or critiquing UI |
| `emil-kowalski:*`, such as `emil-kowalski:animate` | Adding or reviewing animation, gestures, or interface polish |

`/agents:reflect` runs only when the user types its name, and routes what a session taught to the files and checks future agents read. `setup:new-repo` sets up or checks a repository.

Codex and other agents don't read Claude Code plugins. To use the skills there, copy them in with `bunx skills add josefaidt/skills`, as the skills repository's README describes.

## Local setup

`bun run setup` bootstraps a checkout. Every step is idempotent, so re-run it to repair a workspace rather than debugging a half-set-up one. Claude Code sessions run it through a `SessionStart` hook, including in new worktrees.

Search the tree with `git grep`, which never opens a gitignored file such as `.env.local`.

Hooks run the static checks, so a Claude Code session never spends a tool call on them. A `PostToolUse` hook formats each file an `Edit` or `Write` changes, and a `Stop` hook formats, lints, and type checks everything the turn changed and hands any failure back before the turn can end. Do not run the formatter, the linter, or the type checker to confirm an edit; when the hook blocks, fix what it reports. Tests are not part of it, so run the ones a change needs. An agent without these hooks, such as Codex, runs `bun run fmt`, `bun run lint`, and `bun run typecheck` before it finishes.

## Project structure

A TypeScript monorepo on Bun workspaces.

- `apps/` holds what you run or deploy, such as a server, a site, or a CLI. Nothing imports an app.
- `packages/` holds what other workspaces import. A package has an entrypoint and no deploy target.

Every workspace package is named `@workspace/<name>`, and `tsconfig.base.json` names the matching `@workspace/source` export condition, which points the type checker and the tests at a built package's TypeScript source.

## Commands

This project uses `bun`, never `npm` or `pnpm`, at the version pinned in `.bun-version`. Run commands from the repo root.

- `bun run --filter <package-name> <script>` runs one workspace's script; `--filter '*'` fans out to all.
- `bun run test` runs each workspace's Vitest `test` script. Never run `bun test`, which starts Bun's own runner.
- `bun run typecheck` checks every workspace with `bun check`.
- `bun run build` builds each package with a build step into its `dist/`.
- `bun run fmt` and `bun run lint` (oxfmt and type-aware oxlint), with `fmt:check` and `lint:fix`.
- One-off `.ts` scripts run directly with `bun run <file>`.

## Markdown

Write each paragraph and list item in any markdown as one unbroken line, even in a file that is already hard-wrapped, since oxfmt keeps line breaks and never reflows them.

## Commits and pull requests

Commit messages and pull request titles follow Conventional Commits, `type(scope): summary`, and the `commit-msg` hook checks them with commitlint. When a branch needs commits from `main`, rebase it onto `origin/main` and push with `git push --force-with-lease`. Do not merge `main` into it.
