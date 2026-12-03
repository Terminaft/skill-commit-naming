# commit-naming

Скилл для Codex и Claude Code: агент называет каждый коммит `<тип>: <описание>`, где тип — `feat`, `fix`, `docs` или `chore`.

## Правила

- `feat:` — новая функциональность: фича, экран, модуль, новый скилл или инструмент.
- `fix:` — исправление неправильного поведения: баг, падение, неверный текст или данные.
- `docs:` — только документация: README, `AGENTS.md`, гайды, планы, комментарии.
- `chore:` — обслуживание без изменения поведения: зависимости, сборка, CI, скрипты, рефакторинг, правки только в тестах.
- Других типов и скоупов нет: ни `refactor:`, ни `test:`, ни `feat(api):`.
- Описание на английском, в прошедшем времени, со строчной буквы, без точки, до 72 символов: `feat: added report export`.
- Другой язык — только если пользователь или инструкции проекта (`AGENTS.md`, `CLAUDE.md`) явно его задают. Стиль старых коммитов в истории таким указанием не считается. Префикс типа остаётся английским на любом языке.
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
