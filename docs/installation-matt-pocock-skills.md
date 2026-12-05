# Install mattpocock/skills

> [mattpocock/skills](https://github.com/mattpocock/skills) is Matt Pocock's collection of engineering skills. It covers design grilling, TDD, debugging, code review, architecture surveys, issue triage, and more. Most skills load automatically when a task matches; some are also available as `/skill:<name>` commands.

The [`skills`](https://skills.sh) CLI is the supported installer. Install once at the user level and every agent you own reads the same copy.

## Install once, share with every agent

```bash
npx skills@latest add mattpocock/skills -g -s '*' -y \
  -a pi codex claude-code
```

Content is written once to `~/.agents/skills/<name>/`. `-a` only decides where the **links** go: each named agent either reads that shared path directly or gets a symlink from its own skills directory.

| Agent ids | Where it reads skills from |
| --- | --- |
| `pi`, `codex`, `cline`, `cursor`, `gemini-cli`, `github-copilot`, `opencode`, `warp`, `zed`, `kimi-code-cli`, `amp` | `~/.agents/skills/` — shared copy, no link needed |
| `claude-code` | `~/.claude/skills/` — symlinked to the shared copy |
| `antigravity`, `antigravity-cli` | `~/.gemini/config/skills/` — symlinked to the shared copy |
| `qwen-code` | `~/.qwen/skills/` — symlinked to the shared copy |

The installer prints the resolved path for each agent before writing, so the summary line is the authoritative answer for your machine.

### Add an agent later

The skills are already on disk; name the new agent and the CLI only creates its links:

```bash
npx skills@latest add mattpocock/skills -g -s '*' -y -a codex
```

Add `--force` if it reports the skills as already installed and refuses to relink.

### Don't ask for "every agent"

- `-a '*'` (and its shorthand `--all`) links **every** supported agent — 70+ ids in 1.10.x — creating a skills directory for each one, including agents you never installed. Verified on this machine: a single `-a '*'` run created 52 stray directories under `$HOME`.
- Omitting `-a` is not "all agents" either: the CLI reuses `lastSelectedAgents` from `~/.agents/.skill-lock.json`, otherwise it auto-detects what is installed.
- `--dry-run` is ignored by `add` in 1.10.x — it installs anyway. Use `--list` to preview and `-s <names>` to stay narrow.

### Install only some skills

```bash
npx skills@latest add mattpocock/skills -g -y -a pi codex claude-code -s \
  setup-matt-pocock-skills \
  grill-me \
  tdd \
  diagnosing-bugs \
  triage
```

### Common flags

| Flag | Purpose |
| --- | --- |
| `-g, --global` | Install at the user level (`~/.agents/skills/` plus user-level agent dirs) instead of the current repo |
| `-a, --agent <ids>` | Agents to link, space-separated (`pi codex claude-code`). `'*'` means all supported agents — see the warning above |
| `-s, --skill <names>` | Skill names or globs. `'*'` means every skill in the repo |
| `-y, --yes` | Skip prompts (non-interactive) |
| `-l, --list` | List the skills in the repo without installing |
| `--copy` | Copy files instead of symlinking (Windows, sandboxed apps) |
| `--force` | Reinstall skills that are already present |
| `--all` | Shorthand for `-s '*' -a '*' -y` |
| `--json` | Machine-readable output (exact paths per agent) |

```bash
# Browse what's available before committing
npx skills@latest add mattpocock/skills --list
```

## One-time setup per repo

After installing, run `/skill:setup-matt-pocock-skills` once in each project. It asks three questions and writes configuration into that repo:

1. **Which issue tracker?** GitHub, GitLab, Linear, or local files
2. **What triage labels do you use?** (the `/triage` skill needs them)
3. **Where do domain docs (`CONTEXT.md`, ADRs) live?**

Several other skills read this configuration (e.g. `/triage`, `/to-spec`, `/to-tickets`, `/grill-with-docs`), so the wizard is effectively a prerequisite — choose it during install.

## What you get

Skills fall into two groups: **user-invoked** (they only run when you type them, like `/skill:grill-me`; they orchestrate a workflow) and **model-invoked** (they can be loaded automatically when the task fits; they carry the reusable discipline).

Highlights:

| Skill | Trigger | What it does |
| --- | --- | --- |
| `grill-me` | `/skill:grill-me` | Interviews you hard to sharpen a plan or design before writing code |
| `grill-with-docs` | `/skill:grill-with-docs` | The same grilling, plus it writes `CONTEXT.md` and ADRs as decisions land |
| `tdd` | auto + `/skill:tdd` | Red-green-refactor loop for features and fixes |
| `diagnosing-bugs` | auto + `/skill:diagnosing-bugs` | A disciplined, phase-gated loop for tracking down bugs |
| `triage` | auto + `/skill:triage` | Moves issues and external PRs through a triage state machine |
| `code-review` | auto + `/skill:code-review` | Reviews changes since a fixed point against standards and spec |
| `domain-modeling` | auto + `/skill:domain-modeling` | Nails down terminology and the project's ubiquitous language |
| `research` | auto + `/skill:research` | Investigates a question against primary sources and writes up the findings as Markdown |
| `resolving-merge-conflicts` | auto + `/skill:resolving-merge-conflicts` | Walks you through an in-progress merge or rebase conflict |
| `wizard` | auto + `/skill:wizard` | Generates an interactive bash wizard for steps only a human can do |

The full list is at [skills.sh/mattpocock/skills](https://skills.sh/mattpocock/skills).

## Verify

```bash
npx skills@latest list        # skills tracked in the current repo
ls ~/.agents/skills           # the shared copy
ls -l ~/.claude/skills        # links for agents with their own directory
```

## Updating

```bash
npx skills@latest update -g -y            # update global installs
npx skills@latest update -g --discover -y # also pick up skills added upstream
```

`update` is also available as `upgrade`; it refreshes the shared copy in place.

## Scope

A global install writes:

- `~/.agents/skills/<name>/` — the skill content, stored once
- `<agent skills dir>/<name>` — symlinks for agents that keep their own directory (e.g. `~/.claude/skills/`, `~/.gemini/config/skills/`)
- `~/.agents/.skill-lock.json` — source repo, path, and commit per skill, plus `lastSelectedAgents`

Pi reads `~/.agents/skills/` natively, so the `~/.pi/agent/skills/<name>` symlinks written by older CLI versions are redundant leftovers — deleting them changes nothing.

Installing without `-g` is the per-repo form: content goes to `<repo>/.agents/skills/` with a `skills-lock.json` you can commit to pin versions. Running `/skill:setup-matt-pocock-skills` in a project additionally writes project-local config under `.agents/`.

It leaves your model settings, theme, and pi configuration alone.

Uninstall:

```bash
npx skills@latest remove tdd            # remove every agent's link plus the shared copy
npx skills@latest remove tdd -a claude-code   # drop one agent's link only
```
