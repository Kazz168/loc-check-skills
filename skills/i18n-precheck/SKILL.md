---
name: i18n-precheck
description: Pre-localization check of a game's code and engine settings for any source and target language direction (e.g. EN->JA, JA->EN/EFIGS/CJK/RTL). Finds the things that make localization impossible to do well - string concatenation, unnamed format arguments, missing plural/gender/counter handling, hardcoded UI strings, missing locale fonts, wrong line-breaking settings, encoding, and source-language layout assumptions. Use this skill whenever someone asks to "run the i18n precheck", "check my code for localization", "is my code ready for localization / Japanese / English / overseas", "audit strings in the codebase", "ローカライズ前チェック", "海外展開前のコードチェック", "i18nチェック", or mentions localization readiness of code, string formatting, fonts, or word wrap. Read-only. Produces a Markdown report in the user's language. Companion to lockit-check, which covers string tables and reference docs.
---

# i18n Pre-check

Run a read-only review of a game project's code and engine settings and write a report that tells the team what to fix **before** text is sent to a translator or to an AI translation pipeline. The string tables and reference docs themselves are reviewed by the companion skill `lockit-check`; run both for a full picture.

The checks come from one observation: a translator (human or machine) can only translate what the code and the string table let them see. Most localization failures are not translation mistakes. They are decided earlier, by how strings are built and what assumptions the source codebase bakes in.

## Ground rules

- **Read-only.** Never edit, format, or move project files. Write only the report.
- **Local only.** Read files from the working directory. Do not upload, post, or send any project content anywhere. If the agent running this skill is itself cloud-hosted, say so at the top of the report so the team can judge whether unreleased text should have been opened at all.
- **Report, don't fix.** Each finding names the file, the line, a short snippet, why it matters for the target language(s), and the smallest change that would resolve it. The team decides what to change.
- **Do not guess coverage.** If the project is too large to read fully, sample by directory and state exactly what was and was not scanned.
- **Match the user's language.** Write the report and any questions in the language the user prompted in (e.g., Japanese if asked in Japanese, English if asked in English), unless they ask for another language.

## Workflow

1. **Map the project** (1 to 3 minutes, read-only):
   - Engine and language: Unity (C#), Unreal (C++, Blueprint, `.uasset`), Godot (GDScript, C#), web (TypeScript/JavaScript), custom.
   - Source language: infer from existing string tables and UI text literals (e.g., `ja` vs `en`).
   - Existing locale setup, localization API in use (Unity Localization, `FText`, `tr()`, gettext, a message-format library), and font/text rendering setup.
2. **Confirm target languages (minimal intake — ask only what the repo cannot tell you)**:
   - If the user already specified the target language(s) (and source language, if ambiguous), **skip asking** and proceed immediately.
   - Otherwise, report what you inferred (engine and source language) and ask **one concise question**: which target language(s) they plan to ship (e.g., `en`, `ja`, EFIGS, `zh-Hans`/`zh-Hant`, `ko`, `ar`), plus confirm the inferred source language if ambiguous. Do not ask things you can check directly in the codebase (such as vertical text, ruby tags, or typewriter effects).
   - If the user asks to run without questions, assume the natural counterpart (`ja -> en` for Japanese source; `en -> ja` for English source) and mark it as `Assumed` in the report header.
3. **Select the language axis (`references/languages.md`)**:
   - Read `references/languages.md`. Pick the **Source** section matching the project's source language and the union of **Target traits** for all target languages (`no-space-cjk`, `text-expansion`, `plural-gender`, `counters-particles`, `rtl`).
4. **Run the checks (`references/checks.md` + `references/engines.md`)**:
   - Read `references/checks.md` and run every check that applies to the engine, applying the Source notes and active Target traits from `references/languages.md`.
   - Read `references/engines.md` for the engine-specific places to look (Unity Localization Smart Format, Unreal `FText::Format`, Godot `tr()`/`tr_n()`, ICU/CLDR plural rules, fonts, line breaking).
   - Expect most raw grep hits to be logging, key building, and editor-only code; the report lists only player-facing ones, with a count of what was filtered.
5. **Write the report** using `assets/report-template.md`. One file: `i18n-precheck-report.md` in the working directory (or a path the user gives). Keep the summary table at the top short enough to paste into a chat message.
6. **Say what you did not check.** List directories skipped, file types not opened, and checks that need a human (text baked into textures, fixed-width UI, voice lines, and trait-specific visual checks).

## Severity

Use four levels. Put the worst first in the report.

| Level | Meaning | Typical checks |
|---|---|---|
| **Blocker** | The target text cannot be made correct by a translator at all | Concatenation with variables, unnamed positional format arguments, hand-rolled plurals or missing plural/gender/counter/particle handling |
| **High** | Text never reaches the translator, or reaches them without the code's help | Hardcoded UI strings, `FText::FromString` on player-facing text, missing required script font or RTL support |
| **Medium** | Ships broken visually unless someone remembers | No locale-specific font / wrong CJK glyph variant / missing diacritics, wrong line-breaking mode (space-only for CJK or arbitrary mid-word wrap for Latin), manual `\n` or full-width spacing in source |
| **Info** | Fine, but a cheaper or safer option exists | Numbered `{0}` arguments (reorderable, but named is better), `.csv` without a stated encoding |

## What the report must contain

- **Header**: project, engine, source language, target language(s), active traits, scanned scope, localization API in use, raw vs player-facing hit count, and agent environment (`local | cloud-hosted`).
- **Summary table**: counts per severity, plus the three findings the team should read first.
- **Findings**: grouped by check, each with `path:line`, a one-line snippet, why it matters for the target language(s) in one sentence, and the smallest fix. State how many raw hits were filtered as non-player-facing.
- **Not checked**: what a human still has to look at, and a pointer to `lockit-check` for the tables and docs.
- **Three grep commands** the team can rerun without this skill (adapted to the source language).

## Tone

Write for the developers who own the code. State facts and the smallest fix. No praise, no scolding, no "you should have". Do not assume the team's experience level or the size of their studio. If a pattern is common in the engine's own tutorials, say so, because it explains why it is there.

## When the codebase is not a game

The checks still apply to any software with user-facing text. Skip the engine-specific sections and say so.
