# Skills

My agent skills for daily engineering work. The layout follows [mattpocock/skills](https://github.com/mattpocock/skills): `skills/<bucket>/<skill-name>/SKILL.md`.

## Install

This repo is a Claude Code plugin named `smszuo`. Run this once from the root of this repo, then start a new session:

```bash
mkdir -p ~/.claude/skills && ln -s "$PWD" ~/.claude/skills/smszuo
```

Each skill then runs as `/smszuo:<skill-name>`. New and edited skills load in the next session. When you add a bucket, list its folder under `skills` in [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json).

## Engineering

- **[as-is-to-be](./skills/engineering/as-is-to-be/SKILL.md)**: Show a change as AS-IS and TO-BE diagrams on one HTML artifact page.
