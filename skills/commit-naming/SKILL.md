---
name: commit-naming
description: Use whenever you write a git commit message - a regular commit, a merge commit, a squash, an amend, or a reword. Every message starts with a type prefix - feat, fix, docs, or chore - then a colon and a description, in English unless the user or the project's instructions explicitly require another language.
---

# Commit Naming

Every commit message subject has exactly this form, with one of four types:

```text
feat: <description>
fix: <description>
docs: <description>
chore: <description>
```

## Choose the type

- `feat:` adds new behaviour or capability: a feature, a screen, an endpoint, a module, a new skill or tool.
- `fix:` corrects behaviour that is wrong: a bug, a crash, wrong text or data shown to the user, a layout glitch.
- `docs:` changes documentation only: README, `AGENTS.md`, `CLAUDE.md`, guides, plans, code comments. Nothing that runs changes.
- `chore:` maintains the project without changing its behaviour: dependency and toolchain updates, build and CI configuration, scripts, `.gitignore`, a refactor that keeps behaviour, changes to tests only.

When a commit does several of these, pick the type of its main purpose: code plus its documentation is `feat:` or `fix:`. If the commit mixes unrelated changes, split it into separate commits instead of choosing one type for all of them.

No other types and no scopes: never `refactor:`, `test:`, `ci:`, `build:`, `perf:`, `style:`, `doc:`, `feat(api):`, `fix!:` or a message without a prefix. A merge commit uses the type of the work it merges, for example `feat: added report export`.

## Write the description

- English by default. Use another language only when the user or the project's instructions (`AGENTS.md`, `CLAUDE.md`, or similar) explicitly state the commit-message language. The style of existing commits in the history is not such an instruction.
- The prefix stays `feat:`, `fix:`, `docs:` or `chore:` in every language: `fix: исправлен расчёт тарифа`, never `исправление: ...`.
- Describe the completed change in the past tense: `feat: added report export`, `fix: corrected tariff rounding`.
- Start with a lowercase letter after the prefix, keep one space after the colon, no trailing period.
- Keep the subject within 72 characters. Name what changed for the user or the code, not how you worked on it.
- Add a body after a blank line only when the reason or a consequence is not obvious from the diff. Keep trailers the environment requires, such as co-author lines.

## Language of the conversation

This skill fixes the language of commit messages only. Talk to the user about a commit in the language they write in, and keep the message itself in the language the rules above give.

## Existing commits

Apply the format to new commits. Do not rewrite commits that are already pushed just to rename them. Rename an unpushed commit only when the user asks or when you are amending your own commit anyway.

## Examples

| Change | Message |
| --- | --- |
| New export of reports to CSV | `feat: added CSV report export` |
| Crash when the parcel list is empty | `fix: prevented crash on empty parcel list` |
| Rule about CPU load added to AGENTS.md | `docs: added CPU load rule` |
| README install section corrected | `docs: corrected install steps` |
| Kotlin upgraded | `chore: updated Kotlin to 2.3.0` |
| Network client split into smaller classes, same behaviour | `chore: split network client into smaller classes` |
| Feature branch merged into main | `feat: added parcel tracking screen` |
