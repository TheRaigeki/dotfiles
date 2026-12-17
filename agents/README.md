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

## Everyday use

```sh
agent-skills install <owner/repo>        # or a GitHub URL, e.g. https://github.com/nutlope/hallmark
agent-skills install ./my-skill          # a local folder with a SKILL.md (copied in)
agent-skills remove <name>...
agent-skills list                        # every skill and where it comes from
agent-skills update                      # everything; `update impeccable` for impeccable only
git -C ~/dotfiles diff --stat agents     # then commit and push as usual
```

`install`, `remove` and `update` end with `agent-skills sync`, which adds or
removes the Claude Code links, restows, removes duplicate links in
`~/.gemini/config/skills`, and merges read rules for the skill folders into
`~/.gemini/antigravity-cli/settings.json`, so agy loads skill references
without a permission prompt. That file is not stowed because agy also keeps
machine state in it (trusted workspaces).

Downloads go through the `skills` CLI (`pnpm dlx skills`), which also runs the
skills.sh security audits and records the source in the lock file.

## Updates

- Skills with a lock entry are updated by `skills update -g`.
- impeccable has its own installer, which writes a separate build per agent.
  `agent-skills update impeccable` (also used by `install pbakaus/impeccable`)
  installs only the Claude Code build in a throwaway HOME and copies it here,
  together with its subagents. Never run impeccable's own installer: that
  recreates a second, diverging copy. Its engine binary (`scripts/bin/`) is
  gitignored and downloaded by the launcher on first use.
- Shown as "local" by `agent-skills list` and updated by hand: the claudekit
  skills (banner-design, brand, design, design-system, slides, ui-styling),
  ui-ux-pro-max and reel.

## Not in here

Claude Code plugins (stripe, claude-seo) and the skills synced from claude.ai
stay Claude Code only; they depend on Claude Code's own tools.
