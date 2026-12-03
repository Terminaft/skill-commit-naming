---
name: commit-naming
description: Use whenever you write a git commit message - a regular commit, a merge commit, a squash, an amend, or a reword. Every message is "feat: <description>" or "fix: <description>", with the description in English unless the user or the project's instructions explicitly require another language.
---

# Commit Naming

Every commit message subject has exactly this form:

```text
feat: <description>
fix: <description>
```

## Choose the type

- `feat:` adds something new: a feature, a capability, a screen, an endpoint, a module, a new rule or documentation section, a new skill or tool.
- `fix:` corrects or changes something that already exists: a bug, wrong behaviour or text, a layout glitch, a refactor, a dependency or configuration update, an edit of existing documentation.

When a commit does both, pick the type of its main purpose. If the commit mixes unrelated changes, split it into separate commits instead of choosing one type for all of them.

No other types and no scopes: never `docs:`, `chore:`, `refactor:`, `feat(api):`, `fix!:` or a message without a prefix. A merge commit uses the type of the work it merges, for example `feat: added report export`.

## Write the description

- English by default. Use another language only when the user or the project's instructions (`AGENTS.md`, `CLAUDE.md`, or similar) explicitly state the commit-message language. The style of existing commits in the history is not such an instruction.
- The prefix stays `feat:` or `fix:` in every language: `fix: исправлен расчёт тарифа`, never `исправление: ...`.
- Describe the completed change in the past tense: `feat: added report export`, `fix: corrected tariff rounding`.
- Start with a lowercase letter after `feat: ` / `fix: `, keep one space after the colon, no trailing period.
- Keep the subject within 72 characters. Name what changed for the user or the code, not how you worked on it.
- Add a body after a blank line only when the reason or a consequence is not obvious from the diff. Keep trailers the environment requires, such as co-author lines.

## Existing commits

Apply the format to new commits. Do not rewrite commits that are already pushed just to rename them. Rename an unpushed commit only when the user asks or when you are amending your own commit anyway.

## Examples

| Change | Message |
| --- | --- |
| New export of reports to CSV | `feat: added CSV report export` |
| Crash when the parcel list is empty | `fix: prevented crash on empty parcel list` |
| Rule about CPU load added to AGENTS.md | `feat: added CPU load rule` |
| Wording of an existing rule corrected | `fix: clarified disk space rule` |
| Kotlin upgraded | `fix: updated Kotlin to 2.3.0` |
| Feature branch merged into main | `feat: added parcel tracking screen` |
