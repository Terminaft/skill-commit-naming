# commit-naming

A skill for Codex and Claude Code: the agent names every commit `<type>: <description>`, where the type is `feat`, `fix`, `docs`, or `chore`.

The agent talks to you in the language you write in; the commit message follows the rules below whatever that language is.

## Rules

- `feat:` is new functionality: a feature, a screen, a module, a new skill or tool.
- `fix:` corrects wrong behaviour: a bug, a crash, wrong text or data.
- `docs:` is documentation only: README, `AGENTS.md`, guides, plans, comments.
- `chore:` is maintenance without a change in behaviour: dependencies, build, CI, scripts, refactoring, changes to tests only.
- There are no other types and no scopes: no `refactor:`, no `test:`, no `feat(api):`.
- The description is in English, in the past tense, starts with a lowercase letter, has no trailing period, and fits in 72 characters: `feat: added report export`.
- Another language is used only when the user or the project's instructions (`AGENTS.md`, `CLAUDE.md`) state it explicitly. The style of older commits in the history is not such an instruction. The type prefix stays English in every language.
- Commits that are already pushed are not renamed.

Details are in [SKILL.md](skills/commit-naming/SKILL.md).

## Installation

### Codex and Orca

```sh
git clone https://github.com/Terminaft/skill-commit-naming.git ~/Projects/Skills/commit-naming
ln -s ~/Projects/Skills/commit-naming/skills/commit-naming ~/.agents/skills/commit-naming
```

`~/.agents/skills` is Orca's shared skills folder, and Codex reads it too. Do not also install the skill into `~/.codex/skills`, or it will appear in Codex twice.

### Claude Code

```text
/plugin marketplace add Terminaft/skill-commit-naming
/plugin install commit-naming@commit-naming
```

## Updating

- Codex and Orca: `git -C ~/Projects/Skills/commit-naming pull`.
- Claude Code: `/plugin marketplace update commit-naming`, then `/plugin update commit-naming@commit-naming`. Claude Code caches a plugin by version, so raise `version` in `.claude-plugin/plugin.json` with every change to the skill.
- Sessions that are already running do not see the new version: start a new one.

## License

[MIT](LICENSE)
