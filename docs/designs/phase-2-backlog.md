# Phase 2 backlog — fork tuning

Parked findings from the opencode-only trim (2026-12-09), deferred by controller rulings. These are the first candidates for tailoring skills to the owner's workflow.

1. **Dangling-path conventions in skills**: `skills/writing-plans/SKILL.md:16,189,198`, `skills/brainstorming/SKILL.md:246`, `skills/requesting-code-review/SKILL.md:60` still direct plans/specs to `docs/superpowers/plans|specs/` (deleted in trim). Repoint to `docs/designs/` — otherwise an agent following these skills recreates the deleted structure.
2. **Runtime-vs-file wording**: `skills/using-superpowers/SKILL.md:52` — "see Tool Mapping below" points to content that exists only in the plugin-injected session bootstrap (`.opencode/plugins/superpowers.js`), not in the file. Reword to "see the Tool Mapping in the session bootstrap".
3. **Cross-compat code in brainstorming scripts**: `skills/brainstorming/scripts/server.cjs`, `start-server.sh` carry `CLAUDE_CODE_*`, `CODEX_CI`, `.codex-plugin` fallback branches — dead weight for an OpenCode-only fork (works, tests pass, but can be simplified).
4. **visual-companion.md per-harness sections**: `skills/brainstorming/visual-companion.md` has instructions for other harnesses — trim to OpenCode only.
5. **tests/explicit-skill-requests/**: Claude-CLI LLM scripts, never run in this fork — candidate for deletion.
6. **Stale harness mentions in skills/**: ~12 files with textual mentions (frame-template.html, request-conflicts.md, issue.md, sdd-workspace, writing-skills references, "CLAUDE.md, AGENTS.md, GEMINI.md" line in using-superpowers/SKILL.md:56) — clean while tuning each skill.
7. **testing.md intro wording**: "All of them run without a live LLM session" vs `--integration` needing a live OpenCode session — reword to "by default".
