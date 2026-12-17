# agents

Skills shared by all coding agents (Claude Code, Antigravity CLI `agy`,
Codex, Cursor, OpenCode, ...). Every skill exists exactly once, in this
package. Stow ignores this README.

```
agents/
├── .agents/skills/<name>/          the skills (only copy)       ~/.agents -> here
├── .claude/skills/<name>           relative links to the above  Claude Code reads only ~/.claude/skills
├── .claude/agents/impeccable-*.md  impeccable's Claude Code subagents
├── .config/skills/config.yaml      config of the `skills` CLI: install once, link only Claude Code
├── .local/state/skills/.skill-lock.json   where each skill came from (used by `skills update`)
└── .local/bin/agent-skills         sync / update helper
```

`~/.agents/skills` is read directly by agy, Codex, Cursor and OpenCode, so they
need no links. Because stow folds `~/.agents` into a single link to this
package, installers that write there (`skills add`, `skills update`) change
files in this repo, and `git status` shows what they did.

## Install on a new machine

```sh
cd ~/dotfiles && stow agents
agent-skills sync
```

`sync` adds missing Claude Code links, restows, removes duplicate links in
`~/.gemini/config/skills`, and merges read rules for the skill folders into
`~/.gemini/antigravity-cli/settings.json`, so agy loads skill references
without a permission prompt. That file is not stowed because agy also keeps
machine state in it (trusted workspaces).

## Add a skill

```sh
pnpm dlx skills add <owner/repo> -g   # lands in ~/.agents/skills, lock entry written
agent-skills sync                     # turns its Claude Code link into a stowed one
```

For a skill without an installer, copy its folder into `.agents/skills/` and
run `agent-skills sync`.

## Update

```sh
agent-skills update
git -C ~/dotfiles diff --stat agents
```

- Skills with a lock entry are updated by `skills update -g`.
- impeccable has its own installer, which writes a separate build per agent.
  `update` installs only the Claude Code build in a throwaway HOME and copies
  it here, together with its subagents. Never install impeccable for Codex or
  Antigravity: that recreates a second, diverging copy. Its engine binary
  (`scripts/bin/`) is gitignored and downloaded by the launcher on first use.
- Not tracked by a lock, updated by hand: the claudekit skills (banner-design,
  brand, design, design-system, slides, ui-styling), ui-ux-pro-max and reel.

## Not in here

Claude Code plugins (stripe, claude-seo) and the skills synced from claude.ai
stay Claude Code only; they depend on Claude Code's own tools.
