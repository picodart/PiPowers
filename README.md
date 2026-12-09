# PiPowers

Personal fork of [obra/superpowers](https://github.com/obra/superpowers) for use with [OpenCode](https://opencode.ai). This fork is OpenCode-only: all non-OpenCode harness support has been removed, and it intentionally diverges from upstream — it is not meant to be merged back.

## What it is

The superpowers skill library plus a runtime bootstrap for OpenCode: a set of workflow skills (brainstorming, test-driven development, systematic debugging, planning, code review, ...) that get registered into OpenCode sessions via a plugin.

## Installation

- [`.opencode/INSTALL.md`](.opencode/INSTALL.md) — installation guide
- [`docs/README.opencode.md`](docs/README.opencode.md) — full usage guide for OpenCode

## Repository layout

- `skills/` — the 15 skills of the superpowers workflow library
- `.opencode/plugins/superpowers.js` — bootstrap plugin that registers skills and hooks into OpenCode sessions
- `tests/` — OpenCode plugin and structural test suites
- `docs/` — OpenCode guide, testing notes, and this fork's design docs (`docs/designs/`)

## Tests

```bash
bash tests/opencode/run-tests.sh
```
