# PiPowers: opencode-only trim — Design

**Date:** 2026-12-09
**Status:** Approved

## Intent

Личный форк superpowers (PiPowers), расходится с апстримом навсегда. Единственный харнесс — OpenCode. Цель этого изменения — вырезать всю поддержку других харнессов и получить чистую базу для дальнейшего затачивания скиллов под личный флоу владельца.

## Goals

- Репо содержит только opencode-механику: `.opencode/plugins/superpowers.js`, `index.js`, `skills/`, `tests/opencode/` и нейтральные скилловые/структурные тесты.
- В `skills/` нет упоминаний других харнессов.
- Все оставшиеся тесты зелёные; bootstrap в новой opencode-сессии работает.

## Non-goals

- Не трогаем логику `.opencode/plugins/superpowers.js` (V1/V2 dual-compat остаётся; чистка V1 — отдельный будущий шаг).
- Не меняем контент скиллов (кроме блока Platform Adaptation в `using-superpowers/SKILL.md`).
- Не затачиваем скиллы под флоу владельца — это следующие отдельные задачи.

## Anti-goals

- Сломать bootstrap в живой opencode-сессии.

## Approaches

Рассмотрены три подхода:

1. **Хирургическая резка одним заходом** (выбрано): один коммит массовых `git rm` + точечные правки 4 файлов. Нулевой риск, проверяется тестами. V1-чистка плагина отложена.
2. **Резка + чистка плагина**: дополнительно вырезать V1-ветку из 405-строчного плагина. Чище, но рискованнее; отложено отдельным шагом.
3. **Пересборка с нуля**: чистый репо, перенести только `skills/` + `.opencode/`. Отвергнуто: теряется git-история для блэйма своих правок скиллов.

## Decisions

- `assets/` удаляется целиком (логотипы маркетплейсов не нужны) — подтверждено владельцем.
- Дизайн-доки и планы форка живут в `docs/designs/` (старые `docs/plans/` и `docs/superpowers/specs/` — наследие апстрима, удаляются).
- Работа на ветке `dev`.

## Cut list

**Удаляем (git rm -r):** `.claude-plugin/ .codex-plugin/ .cursor-plugin/ .devin-plugin/ .kimi-plugin/ .muse-plugin/ .antigravity-plugin/ .hermes-plugin/ .pi/ .agents/ hooks/ .github/ assets/ docs/plans/ docs/superpowers/ docs/windows/`

**Удаляем (git rm):** `gemini-extension.json GEMINI.md RELEASE-NOTES.md .version-bump.json .pre-commit-config.yaml AGENTS.md docs/porting-to-a-new-harness.md docs/README.kimi.md`

**Удаляем (git rm -r):** `tests/antigravity tests/claude-code tests/codex tests/codex-plugin-sync tests/devin tests/hermes tests/hooks tests/kimi tests/pi tests/version-bump`

**Удаляем (git rm):** `scripts/bump-version.sh scripts/package-codex-plugin.sh scripts/render-antigravity-logo.sh scripts/sync-to-codex-plugin.sh` и `skills/using-superpowers/references/{claude-code,codex,pi,antigravity,hermes,muse,gemini}-tools.md`

**Правим:**
- `skills/using-superpowers/SKILL.md` — секция Platform Adaptation → под OpenCode.
- `package.json` — убрать секцию `"pi"` и keyword `pi-package`.
- `README.md` — короткий README личного форка.
- `AGENTS.md` — минимальный контекст личного форка вместо апстрим-гайда контрибьютора.
- `.gitattributes` — убрать паттерны удалённых hooks/cmd.
- `docs/testing.md` — актуализировать под оставшиеся сьюты.

## Acceptance

- `bash tests/opencode/run-tests.sh` зелёный; структурные тесты зелёные.
- `git grep -iE 'claude|codex|cursor|antigravity|hermes|kimi|muse|devin|gemini|copilot|windsurf' -- skills/` → пусто.
- В `package.json` нет секции `pi`.
- Новая opencode-сессия подхватывает bootstrap.
- Всё на ветке `dev`, запушено в origin.
