# commit-naming

Скилл для Codex и Claude Code: агент называет каждый коммит `feat: <описание>` или `fix: <описание>`.

## Правила

- `feat:` — что-то новое: функциональность, экран, модуль, новое правило или раздел документации.
- `fix:` — исправление или изменение существующего: баг, рефакторинг, обновление зависимостей и настроек, правка документации.
- Других типов и скоупов нет: ни `docs:`, ни `chore:`, ни `feat(api):`.
- Описание на английском, в прошедшем времени, со строчной буквы, без точки, до 72 символов: `feat: added report export`.
- Другой язык — только если пользователь или инструкции проекта (`AGENTS.md`, `CLAUDE.md`) явно его задают. Стиль старых коммитов в истории таким указанием не считается. Префикс `feat:` / `fix:` остаётся на любом языке.
- Уже запушенные коммиты не переименовываются.

Подробности — в [SKILL.md](skills/commit-naming/SKILL.md).

## Установка

### Codex и Orca

```sh
git clone https://github.com/Terminaft/skill-commit-naming.git ~/Projects/Skills/commit-naming
ln -s ~/Projects/Skills/commit-naming/skills/commit-naming ~/.agents/skills/commit-naming
```

`~/.agents/skills` — общая папка скиллов Orca, её читает и Codex. Не ставьте скилл ещё и в `~/.codex/skills`, иначе в Codex он появится дважды.

### Claude Code

```text
/plugin marketplace add Terminaft/skill-commit-naming
/plugin install commit-naming@commit-naming
```

## Обновление

- Codex и Orca: `git -C ~/Projects/Skills/commit-naming pull`.
- Claude Code: `/plugin marketplace update commit-naming`, затем `/plugin update commit-naming@commit-naming`. Claude Code кеширует плагин по версии, поэтому при каждом изменении скилла повышайте `version` в `.claude-plugin/plugin.json`.
- Уже запущенные сессии новую версию не видят: нужна новая сессия.

## Лицензия

[MIT](LICENSE)
