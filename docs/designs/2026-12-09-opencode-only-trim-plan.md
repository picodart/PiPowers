# PiPowers: opencode-only trim — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Вырезать из форка всю поддержку харнессов, кроме OpenCode; логику opencode-плагина не трогать.

**Architecture:** Первый коммит на ветке `dev` — массовые `git rm`-удаления (~45 путей) + правки консистентности (`package.json`, `.gitattributes`). Затем точечные правки 4 текстовых файлов (`SKILL.md`, `README.md`, `AGENTS.md`, `docs/testing.md`). Финал — полный прогон тестов и пуш.

**Tech Stack:** git/bash, markdown. Тесты: `bash tests/opencode/run-tests.sh` (bash+node), структурные `test-*.sh`.

**Spec:** `docs/designs/2026-12-09-opencode-only-trim-design.md`

## Global Constraints

- `.opencode/plugins/superpowers.js` и `index.js` не изменять.
- Контент скиллов не менять, кроме блока Platform Adaptation в `skills/using-superpowers/SKILL.md`.
- Каждый коммит — один смысл; всё на ветке `dev`.
- Новых зависимостей нет; состав `skills/` (15 скиллов) не меняется.

## Review Focus

1. Живой код/тест ссылается на удалённый файл → красные тесты. Покрытие: полный прогон оставшихся тестов в Task 1 и Task 5.
2. Упоминания чужих харнессов остались в `skills/` → мусор в контексте сессий. Покрытие: grep-шаг в Task 2.
3. Секция `"pi"` в `package.json` осталась → битая ссылка на удалённый `.pi/`. Покрытие: проверка `package.json` в Task 1.
4. Bootstrap сломан → форк мёртв. Покрытие: `tests/opencode` в Task 1 и Task 5; живая сессия — приёмка владельцем в Task 5.
5. `.gitattributes` держит паттерны удалённых hooks/cmd → мёртвые правила. Покрытие: проверка в Task 1.

---

### Task 1: Ветка dev + коммит документов + массовая резка + консистентность

**Files:**
- Commit: `docs/designs/2026-12-09-opencode-only-trim-design.md`, `docs/designs/2026-12-09-opencode-only-trim-plan.md` (уже записаны, untracked)
- Delete (git rm -r): `.claude-plugin/ .codex-plugin/ .cursor-plugin/ .devin-plugin/ .kimi-plugin/ .muse-plugin/ .antigravity-plugin/ .hermes-plugin/ .pi/ .agents/ hooks/ .github/ assets/ docs/plans/ docs/superpowers/ docs/windows/`
- Delete (git rm): `gemini-extension.json GEMINI.md RELEASE-NOTES.md .version-bump.json .pre-commit-config.yaml AGENTS.md docs/porting-to-a-new-harness.md docs/README.kimi.md`
- Delete (git rm -r): `tests/antigravity tests/claude-code tests/codex tests/codex-plugin-sync tests/devin tests/hermes tests/hooks tests/kimi tests/pi tests/version-bump`
- Delete (git rm): `scripts/bump-version.sh scripts/package-codex-plugin.sh scripts/render-antigravity-logo.sh scripts/sync-to-codex-plugin.sh`
- Delete (git rm): `skills/using-superpowers/references/claude-code-tools.md skills/using-superpowers/references/codex-tools.md skills/using-superpowers/references/pi-tools.md skills/using-superpowers/references/antigravity-tools.md skills/using-superpowers/references/hermes-tools.md skills/using-superpowers/references/muse-tools.md skills/using-superpowers/references/gemini-tools.md`
- Modify: `package.json` (удалить keyword `"pi-package"` в строке 8 и секцию `"pi"` в строках 15–22; JSON остаётся валидным), `.gitattributes` (удалить паттерны для `hooks/` и `*.cmd`, если есть)

**Interfaces:**
- Consumes: ничего (первая задача).
- Produces: ветка `dev`; репо без не-opencode харнессов; `package.json` без секции `pi`; закоммиченные дизайн-док и план.

- [ ] **Step 1: Создать ветку.** `git checkout -b dev`; проверить: `git branch --show-current` → `dev`.

- [ ] **Step 2: Закоммитить документы.** `git add docs/designs/ && git commit -m "docs: add opencode-only trim design and plan"`.

- [ ] **Step 3: Резка.** Выполнить `git rm -r` и `git rm` по всем спискам Files выше. Проверка: `git status --short` показывает только staged-удаления и 2 modification (`package.json`, `.gitattributes`); `ls skills/using-superpowers/references/` → пусто или директория отсутствует.

- [ ] **Step 4: Правки консистентности.** В `package.json` удалить keyword `"pi-package"` и секцию `"pi"`. В `.gitattributes` удалить паттерны, ссылающиеся на удалённые `hooks/`/`*.cmd`. Проверка: `node -e "JSON.parse(require('fs').readFileSync('package.json','utf8'))"` — без ошибок; `grep -n '"pi"' package.json` → пусто; `grep -n 'hooks\|cmd' .gitattributes` → пусто.

- [ ] **Step 5: Прогон тестов.** `bash tests/opencode/run-tests.sh` → все зелёные. Затем структурные: `bash tests/skill-layout/test-no-dev-files-in-skills.sh`, `bash tests/skill-size/test-skill-size.sh`, `bash tests/sdd-helper-paths/test-sdd-helper-paths.sh`, `bash tests/diagnosing-superpowers/test-skill-structure.sh`, `bash tests/brainstorm-server/start-server.test.sh`, `bash tests/brainstorm-server/stop-server.test.sh`, `bash tests/writing-skills/test-render-graphs.sh` → зелёные (если какой-то падает по причинам, не связанным с резкой — зафиксировать в отчёте, не чинить самовольно). `tests/explicit-skill-requests/` — LLM-зависимые, НЕ запускать. `tests/shell-lint/test-lint-shell.sh` — запустить; если ругается на удалённые скрипты, которых больше нет — проверить, что линтер не сканирует несуществующие пути, и зафиксировать.

- [ ] **Step 6: Commit.** `git add -A && git commit -m "Remove all non-OpenCode harness support"`.

### Task 2: SKILL.md — Platform Adaptation под OpenCode

**Files:**
- Modify: `skills/using-superpowers/SKILL.md` (секция `## Platform Adaptation`, около строк 52–61)

**Interfaces:**
- Consumes: Task 1 (`references/*-tools.md` удалены).
- Produces: `SKILL.md` без упоминаний других харнессов; поведение скилла для opencode не меняется (tool-mapping уже в секции «Tool Mapping for OpenCode» ниже).

- [ ] **Step 1: Правка.** Удалить секцию `## Platform Adaptation` (список «Claude Code: `references/claude-code-tools.md`» и т.д.). На её место — одно короткое предложение-мост в стиле файла: «This fork runs only in OpenCode — see Tool Mapping below.». Секцию `## Tool Mapping for OpenCode` и остальной контент файла НЕ трогать.

- [ ] **Step 2: Проверка grep.** `git grep -iE 'claude|codex|cursor|antigravity|hermes|kimi|muse|devin|gemini|copilot|windsurf' -- skills/` → 0 результатов.

- [ ] **Step 3: Прогон структурных тестов.** Те же, что в Task 1 Step 5 (структурные + tests/opencode/run-tests.sh) → зелёные.

- [ ] **Step 4: Commit.** `git add skills/using-superpowers/SKILL.md && git commit -m "using-superpowers: OpenCode-only Platform Adaptation"`.

### Task 2.5: writing-skills — починить dangling-ссылки на удалённые references

*Добавлена после ревью Task 2: вскрыт дефект разведки — в skills/ остались ссылки на удалённые в Task 1 файлы. Scope ruling: чиним только dangling-ссылки; невинные текстовые упоминания харнессов в контенте скиллов — фаза затачивания, не трогать.*

**Files:**
- Modify: `skills/writing-skills/SKILL.md:12`

**Interfaces:**
- Consumes: Task 1 (`references/*-tools.md` удалены).
- Produces: `writing-skills/SKILL.md` без битых ссылок и упоминаний чужих рантаймов.

- [ ] **Step 1: Правка.** Заменить строку 12 целиком на: `**Personal skills live in your runtime's skills directory** — for this fork, that's the `skills/` directory of the PiPowers repo.` Ничего другое в файле не менять.

- [ ] **Step 2: Проверка.** `git grep -nE 'references/(claude-code|codex|pi|antigravity|hermes|muse|gemini)-tools\.md|~/\.claude|~/\.agents' -- skills/` → попадания только в `skills/writing-skills/references/CLAUDE_MD_TESTING.md` (учебные анти-примеры, не трогать).

- [ ] **Step 3: Тесты.** `bash tests/skill-layout/test-no-dev-files-in-skills.sh` → зелёный.

- [ ] **Step 4: Commit.** `git add skills/writing-skills/SKILL.md && git commit -m "writing-skills: fix dangling harness references"`.

### Task 3: README.md — короткий README личного форка

**Files:**
- Rewrite: `README.md`

**Interfaces:**
- Consumes: Task 1 (структура репо зафиксирована).
- Produces: README без упоминаний чужих харнессов.

- [ ] **Step 1: Rewrite.** Новый короткий README: что это — личный форк superpowers (PiPowers), opencode-only, расходится с апстримом; установка в OpenCode — сослаться на `.opencode/INSTALL.md` и `docs/README.opencode.md`; структура: `skills/` (15 скиллов), `.opencode/plugins/superpowers.js` (bootstrap-плагин), `tests/`; как гонять тесты: `bash tests/opencode/run-tests.sh`. Без упоминаний других харнессов.

- [ ] **Step 2: Проверка grep.** `git grep -iE 'claude|codex|cursor|antigravity|hermes|kimi|muse|devin|gemini|copilot|windsurf' -- README.md` → 0 результатов.

- [ ] **Step 3: Commit.** `git add README.md && git commit -m "README: personal OpenCode-only fork"`.

### Task 4: AGENTS.md — контекст личного форка

**Files:**
- Rewrite: `AGENTS.md` (новый файл; старый удалён в Task 1)

**Interfaces:**
- Consumes: Task 1.
- Produces: AGENTS.md — то, что грузится в opencode-сессии в этом репо.

- [ ] **Step 1: Rewrite.** Минимальный AGENTS.md (~10 строк): это личный форк obra/superpowers под OpenCode (PiPowers), расходится с апстримом; гайдлайны контрибуции апстрима не применяются; скиллы в `skills/` затачиваются под личный флоу владельца; bootstrap — `.opencode/plugins/superpowers.js` (не модифицировать без нужды); работа на ветке `dev`; тесты — `bash tests/opencode/run-tests.sh`; дизайн-доки — `docs/designs/`.

- [ ] **Step 2: Commit.** `git add AGENTS.md && git commit -m "AGENTS.md: personal fork context"`.

### Task 5: Финальная верификация + пуш

**Files:**
- Modify: `docs/testing.md` (актуализировать под оставшиеся сьюты)

**Interfaces:**
- Consumes: Tasks 1–4.
- Produces: запушенная ветка `dev` в origin.

- [ ] **Step 1: Полный прогон.** `bash tests/opencode/run-tests.sh` + все структурные из Task 1 Step 5 → зелёные.

- [ ] **Step 2: Финальный grep.** `git grep -iE 'claude|codex|cursor|antigravity|hermes|kimi|muse|devin|gemini|copilot|windsurf'` → попадания только в `docs/designs/*` (документы о самой резке).

- [ ] **Step 3: Актуализировать docs/testing.md.** Убрать перечисления удалённых сьютов (codex-plugin-sync, kimi, claude-code, яваскрипт-mentions других харнессов); секцию про `evals/`/quorum сократить до одной строки «не используется в этом форке» или удалить; оставить: tests/opencode, brainstorm-server, структурные сьюты и способ запуска. Прочие живые упоминания чужих харнессов в `docs/` (кроме docs/designs и docs/README.opencode.md) вычистить.

- [ ] **Step 4: Commit.** `git add docs/testing.md && git commit -m "docs: refresh testing guide"`.

- [ ] **Step 5: Пуш.** `git push -u origin dev`.

- [ ] **Step 6: Живой смоук (владелец).** Открыть новую opencode-сессию в репо и убедиться, что bootstrap using-superpowers загружается. Это финальная приёмка.
