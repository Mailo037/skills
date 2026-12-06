# skills

My skills for AI coding agents. They work with Claude Code, Codex, Antigravity, OpenCode, Cursor, Copilot and any other agent that reads `SKILL.md` files.

## Skills

| Skill | When it runs | What it does |
|---|---|---|
| [`dev-build`](dev-build/SKILL.md) | Work on any project, or say "dev-build" | No AI credit in commits or PRs, short answers, a screenshot after UI work, keeps docs current, gives big text jobs and big tests to cheaper agents, release steps |
| [`app-make`](app-make/SKILL.md) | Making or changing an app, or say "app-make" | Always maintains `design.md` and `agents.md`, picks the stack ("lightweight" = Tauri + Svelte), custom titlebar, own icon set, one set of colours, spacing and fonts, fixed base components, fades instead of popping, faded scroll edges |

## Layout

```
<skill-name>/
  SKILL.md
```

Each `SKILL.md` starts with a `name` and a `description`. The agent reads the description and loads the skill on its own when it fits.

## Install

Copy each skill folder into your agent's skills folder:

| Agent | Folder |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.codex/skills/` |
| OpenCode | `~/.config/opencode/skills/` |
| Antigravity | `~/.gemini/antigravity/skills/` |
| Cursor | `~/.cursor/skills/` |
| Copilot | `~/.copilot/skills/` |
| Shared (many agents) | `~/.agents/skills/` |

Quick install (macOS/Linux):

```sh
git clone <this-repo-url> skills
for d in ~/.claude/skills ~/.codex/skills ~/.config/opencode/skills ~/.gemini/antigravity/skills ~/.cursor/skills ~/.copilot/skills ~/.agents/skills; do
  mkdir -p "$d" && cp -r skills/*/ "$d"
done
```

Windows (PowerShell):

```powershell
git clone <this-repo-url> skills
foreach ($d in "$HOME\.claude\skills","$HOME\.codex\skills","$HOME\.config\opencode\skills","$HOME\.gemini\antigravity\skills","$HOME\.cursor\skills","$HOME\.copilot\skills","$HOME\.agents\skills") {
  New-Item -ItemType Directory -Force $d | Out-Null
  Get-ChildItem skills -Directory | Where-Object Name -ne '.git' | Copy-Item -Destination $d -Recurse -Force
}
```

## Add a new skill

1. Make a folder with the skill's name.
2. Put a `SKILL.md` in it with `name` and `description` at the top.
3. Add a row to the table above.
