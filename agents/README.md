# agents

Global rules and skills shared by all coding agents. Stow ignores this README.

```
agents/
├── .claude/CLAUDE.md                      global rules (only copy)
├── .gemini/GEMINI.md                      link to CLAUDE.md, for Antigravity CLI (`agy`)
├── .config/skills/config.yaml             config of the `skills` CLI
├── .local/state/skills/.skill-lock.json   which skills are installed, and from where
└── .local/bin/agent-skills                helper for everything below
```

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
skills that are already there are skipped.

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

## Codex

Codex reads its rules from `~/.codex/AGENTS.md`. Once it is installed, add
`agents/.codex/AGENTS.md` as a link to `../.claude/CLAUDE.md`, allow it in
`.gitignore`, and run `agent-skills restore`.
