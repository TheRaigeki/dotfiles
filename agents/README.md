# agents

Global rules and skills shared by all coding agents. Stow ignores this README.

```
agents/
├── AGENTS.md                              global rules (only copy)
├── .claude/CLAUDE.md                      link to AGENTS.md, for Claude Code
├── .gemini/GEMINI.md                      link to AGENTS.md, for Antigravity CLI (`agy`)
├── .codex/AGENTS.md                       link to AGENTS.md, for Codex
├── .config/skills/config.yaml             config of the `skills` CLI
├── .local/state/skills/.skill-lock.json   which skills are installed, and from where
└── .local/bin/agent-skills                helper for everything below
```

Edit only `AGENTS.md`. Each agent looks for its global rules under its own name,
hence the links; they work no matter when an agent is installed.

This repo is public: keep anything private out of the rules.

The skills themselves are not in git. They are installed from GitHub into
`~/.agents/skills`, which agy and Codex read directly. Claude Code
reads only `~/.claude/skills`, so it gets a link per skill.

## Install on a new machine

Needs stow, jq, rsync, Node, and a GitHub login for private skill repos.

```sh
~/dotfiles/agents/.local/bin/agent-skills restore
```

Do not run `stow agents` first on a machine without `~/.claude`: stow would link
the whole folder into this repo. `restore` creates the folders, then runs stow.
It installs the latest version of each skill and can be run again at any time;
skills that are already there are skipped. If stow reports a conflict, an agent
has already created its own rules file: move that file away and run it again.

## Everyday use

```sh
agent-skills install <owner/repo>    # or a GitHub URL
agent-skills remove <name>...
agent-skills list                    # every skill and where it comes from
agent-skills update
```

Commit the lock file afterwards. Updates replace local edits to a skill, so
change your own skills in their repos.

impeccable has its own installer and is not in the lock file. `agent-skills`
handles it; do not run its installer directly, it would create a second copy.
