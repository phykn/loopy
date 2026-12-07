<h1 align="center">loopy</h1>

<p align="center">A skill for Claude Code and Codex that reviews and fixes your work until only minor issues are left.</p>

<p align="center">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fphykn%2Floopy%2Fmain%2F.claude-plugin%2Fplugin.json&query=%24.version&label=version&prefix=v" alt="version">
  <img src="https://img.shields.io/badge/Claude%20Code-plugin-orange" alt="Claude Code plugin">
  <img src="https://img.shields.io/badge/Codex-plugin-black" alt="Codex plugin">
</p>

- Works on code, documents, prompts, and plans
- Spawns a fresh reviewer every round, with no history, so it judges the work as it is
- Asks which models review and fix, from the ones available
- Judges each finding before fixing it, and records why it rejected any
- Stops when a round has no critical or major problems it accepts, then fixes the minor ones worth fixing without another review

## Install

Claude Code:

```text
/plugin marketplace add phykn/loopy
/plugin install loopy@loopy
```

Codex:

```text
codex plugin marketplace add phykn/loopy
codex plugin add loopy@loopy
```

## Use

Ask in your own language, and the skill starts by itself:

```text
Review src/parser.py until only nits are left
Get independent reviews of this plan and keep improving it until only minor issues come up
```
