---
name: i18n-precheck
description: Pre-localization check of a game's code and engine settings, written from the point of view of a Japanese translator. Finds the things that make a Japanese (or any CJK) version impossible to translate well - string concatenation, unnamed format arguments, hand-rolled plurals, hardcoded UI strings, missing locale fonts, line-breaking settings that break Japanese, encoding. Use this skill whenever someone asks to "run the i18n precheck", "check my code for localization", "is my code ready for Japanese", "audit strings in the codebase", or mentions localization readiness of code, string formatting, fonts, or word wrap. Read-only. Produces a Markdown report. Companion to lockit-check, which covers string tables and reference docs.
---

# i18n Pre-check

Run a read-only review of a game project's code and engine settings and write a report that tells the team what to fix **before** text is sent to a translator or to an AI translation pipeline. The string tables and reference docs themselves are reviewed by the companion skill `lockit-check`; run both for a full picture.

The checks come from one observation: a translator (human or machine) can only translate what the code and the string table let them see. Most Japanese localization failures are not translation mistakes. They are decided earlier, by how strings are built and what context travels with them.

## Ground rules

- **Read-only.** Never edit, format, or move project files. Write only the report.
- **Local only.** Read files from the working directory. Do not upload, post, or send any project content anywhere. If the agent running this skill is itself cloud-hosted, say so at the top of the report so the team can judge whether unreleased text should have been opened at all.
- **Report, don't fix.** Each finding names the file, the line, a short snippet, why it matters for Japanese, and the smallest change that would resolve it. The team decides what to change.
- **Do not guess coverage.** If the project is too large to read fully, sample by directory and state exactly what was and was not scanned.

## Workflow

1. **Map the project** (2 to 5 minutes of work, not more):
   - Engine and language: Unity (C#), Unreal (C++, Blueprint, `.uasset`), Godot (GDScript, C#), web (TypeScript/JavaScript), custom.
   - Where user-facing text lives: the localization API in use (Unity Localization, `FText`, `tr()`, gettext, a message-format library) and any text hardcoded in source.
   - Font and text rendering setup: TextMeshPro font assets, Unreal font faces and composite fonts, Godot theme fonts, CSS `font-family`.
2. **Read `references/checks.md`** and run every check that applies to the engine. Each check has grep patterns, what counts as a hit, and what does not (false positives to ignore). Expect most raw hits to be logging, key building, and editor-only code; the report lists only player-facing ones, with a count of what was filtered.
3. **Read `references/engines.md`** for the engine-specific places to look (Unity Localization Smart Format, Unreal `FText::Format`, Godot `tr()` and `.translation`, ICU/CLDR plural rules).
4. **Write the report** using `assets/report-template.md`. One file: `i18n-precheck-report.md` in the working directory (or a path the user gives). Keep the summary table at the top short enough to paste into a chat message.
5. **Say what you did not check.** List directories skipped, file types not opened, and checks that need a human (text baked into textures, fixed-width UI, voice lines).

## Severity

Use four levels. Put the worst first in the report.

| Level | Meaning | Typical checks |
|---|---|---|
| **Blocker** | The Japanese text cannot be made correct by a translator at all | Concatenation with variables, unnamed positional format arguments, `count + "items"` style plurals |
| **High** | Text never reaches the translator, or reaches them without the code's help | Hardcoded UI strings, `FText::FromString` on player-facing text |
| **Medium** | Ships broken visually unless someone remembers | No locale-specific font, line breaking that only works with spaces |
| **Info** | Fine, but a cheaper or safer option exists | Numbered `{0}` arguments (reorderable, but named is better), `.csv` without a stated encoding |

## What the report must contain

- **Summary table**: counts per severity, plus the three findings the team should read first.
- **Findings**: grouped by check, each with `path:line`, a one-line snippet, why it matters for Japanese in one sentence, and the smallest fix. State how many raw hits were filtered as non-player-facing.
- **Localization API in use**: which mechanism the project already has (this decides what the smallest fix looks like).
- **Not checked**: what a human still has to look at, and a pointer to `lockit-check` for the tables and docs.
- **Three grep commands** the team can rerun without this skill (see `README.md`).

## Tone

Write for the developers who own the code. State facts and the smallest fix. No praise, no scolding, no "you should have". Do not assume the team's experience level or the size of their studio. If a pattern is common in the engine's own tutorials, say so, because it explains why it is there.

## When the codebase is not a game

The checks still apply to any software with user-facing text. Skip the engine-specific sections and say so.
