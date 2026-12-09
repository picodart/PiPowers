# Testing Superpowers

This fork is OpenCode-only. Tests live in `tests/` and cover the plugin's non-LLM code: brainstorm-server JS, the OpenCode plugin (loading, bootstrap caching, hooks, skill registration), and structural checks over the skills themselves. All of them run without a live LLM session.

Behavior evals (the former `evals/` quorum harness) are not used in this fork.

## OpenCode plugin tests

`tests/opencode/` — run the whole suite with:

```bash
bash tests/opencode/run-tests.sh
```

Covers plugin loading, bootstrap caching, session bootstrap, hook registration, and skill registration. Tests that need a live OpenCode session are skipped by default; pass `--integration` to run them.

## Brainstorm server tests

`tests/brainstorm-server/` — node test suite for the brainstorm server JS code, plus bash tests for the start/stop lifecycle scripts.

```bash
cd tests/brainstorm-server
npm ci     # first time only
npm test   # node suites + start-server / stop-server bash tests
```

The lifecycle tests can also be run directly: `bash tests/brainstorm-server/start-server.test.sh`, `bash tests/brainstorm-server/stop-server.test.sh`, `bash tests/brainstorm-server/windows-lifecycle.test.sh`.

## Structural suites

Fast checks over `skills/` and `tests/` — run each script directly:

```bash
bash tests/skill-layout/test-no-dev-files-in-skills.sh     # no dev logs / pressure scenarios shipped inside skills
bash tests/skill-size/test-skill-size.sh                   # every SKILL.md stays under the compaction size budget
bash tests/sdd-helper-paths/test-sdd-helper-paths.sh       # helper scripts are referenced by absolute path
bash tests/diagnosing-superpowers/test-skill-structure.sh  # frontmatter, referenced files, leak scan
bash tests/shell-lint/test-lint-shell.sh                   # ShellCheck / shfmt over shell scripts
bash tests/writing-skills/test-render-graphs.sh            # render-graphs script behavior
bash tests/systematic-debugging/test-find-polluter.sh      # find-polluter helper file-matching
```

Notes:

- `test-render-graphs.sh` needs Graphviz (`dot`) on `PATH`; the cases that actually render fail without it.
- `tests/explicit-skill-requests/` contains LLM-driven multi-turn scenario scripts. They are not part of the automated suite and are not run in this fork.
