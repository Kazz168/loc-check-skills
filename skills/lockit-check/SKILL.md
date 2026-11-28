---
name: lockit-check
description: Review the localization kit (the "lockit") of a game for any source and target language direction (e.g. EN->JA, JA->EN/EFIGS/CJK/RTL) before it goes to a translator or an AI translation pipeline - string tables, dialogue data, glossary, character voice sheet, world and scenario docs, variables sheet. Reports which context translators would be missing (speaker, listener, scene, omitted subjects, length limits, plurals/gender/counters, official romanization or readings) and the smallest additions that fix it. Use this skill whenever someone asks to "check the lockit", "review the string table", "is our dialogue data ready for translation", "what does the translator need from us", "audit narrative data for localization", "ロックキットを確認して", "翻訳データのチェック", "海外展開前のテキスト確認", or mentions loc kit, string table columns, character sheets, or translator context. Read-only. Produces a Markdown report in the user's language. Companion to i18n-precheck, which covers code and engine settings.
---

# Lockit Check

Review what a translator would receive and report what is missing. The lockit is everything that travels with the strings: the table itself, the dialogue data, and the reference documents. This skill does not read game code; that is `i18n-precheck`.

The premise: a translator, human or machine, can only translate what the lockit shows them. Depending on the source and target languages, missing context forces guesses — pronouns, politeness, and verb endings when translating into register-heavy languages (`ja`, `ko`, EFIGS), or omitted subjects, character voice, plurals, and grammatical gender when translating from Japanese into overseas languages. Guesses are where most localization complaints come from.

## Ground rules

- **Read-only.** Never edit the tables or the docs. Write only the report.
- **Local only.** Read files in the working directory. Do not send content anywhere. If the agent is cloud-hosted, say so at the top of the report; unreleased story text may not belong in it.
- **Report, don't rewrite.** Say what is missing, why it matters for the target language(s) in one sentence, and the smallest addition. Do not propose new story content, names, or lines.
- **Say what you did not read.** If a table has thousands of rows, sample by scene and state the sample. If docs or sheets live outside the repository, mark them as `Not checked (external)` rather than flagging them as missing.
- **Match the user's language.** Write the report and any questions in the language the user prompted in (e.g., Japanese if asked in Japanese, English if asked in English), unless they ask for another language.

## Workflow

1. **Find the lockit** (1 to 3 minutes, read-only):
   - String tables: `.csv`, `.tsv`, `.xlsx`, `.json`, `.po`/`.pot`, `.resx`, Unity Localization `StringTable` assets, Unreal `.manifest`/`.archive`/PO exports, Godot `.csv`/`.translation`, dialogue formats (Yarn `.yarn`, Ink `.ink`, Ren'Py `.rpy`, Wesnoth WML `.cfg`, custom JSON/YAML).
   - Dialogue data separate from the table: ScriptableObjects, JSON with actor fields, spreadsheet exports.
   - Reference docs: glossary, character sheet, world/setting docs, scenario/synopsis, variables sheet. Look in `docs/`, `design/`, `loc/`, `localization/`, `narrative/`, `wiki/`, and the repo root.
   - Infer the **source language** from the tables found.
2. **Confirm target languages and external docs (minimal intake — ask only what the repo cannot tell you)**:
   - If the user already specified the target language(s) and whether any lockit/reference docs live outside the repo, **skip asking** and proceed immediately.
   - Otherwise, briefly state what you found (table format, inferred source language, docs found in repo) and ask **at most two concise questions**:
     1. Which target language(s) they plan to ship (e.g., `en`, `ja`, EFIGS, `zh-Hans`/`zh-Hant`, `ko`, `ar`), plus confirm the source language if ambiguous.
     2. Whether any string tables or reference docs (character sheet, glossary, variables sheet) live outside the repo (e.g., Google Sheets, Notion), so you don't flag them as missing.
   - If the user asks to run without questions, assume the natural counterpart (`ja -> en` for Japanese source; `en -> ja` for English source) and mark it as `Assumed` in the report header.
3. **Select the language axis (`references/languages.md`)**:
   - Read `references/languages.md`. Pick the **Source** section matching the project's source language and the union of **Target traits** for all target languages (`register-heavy`, `plural-gender`, `counters-particles`, `text-expansion`, `no-space-cjk`, `rtl`).
4. **Read `references/checks.md`** and run all six checks, applying the Source notes and active Target traits from `references/languages.md`.
5. **Read `references/formats.md`** for what each table format can and cannot carry (PO has `#.` comments and `msgctxt`; Unity tables have per-entry metadata; Yarn has `Character:` prefixes; WML has `speaker=`), so the fix you propose fits the format the team already uses.
6. **Write the report** with `assets/report-template.md`. One file: `lockit-check-report.md` in the working directory or a path the user gives.
7. **Say what still needs a person**: whether the docs are current, whether shared lines are intentional, which names need a decided reading or official romanization, and any external docs not in the repo.

## Severity

| Level | Meaning | Typical findings |
|---|---|---|
| **High** | The translator will guess on most dialogue lines | No speaker or listener on dialogue; no character voice sheet (when not kept externally); lines sorted by key instead of scene |
| **Medium** | The translator will guess on some lines, or ship overflow | No `max_length` (or wrong unit) on UI strings; shared lines with no gender or register variant; no glossary; no variables sheet; hard `\n` breaks in Japanese source dialogue |
| **Info** | Works, but a cheaper habit exists | No `notes` column; glossary without readings (`en -> ja`) or official romanization/wordplay notes (`ja -> overseas`); no screenshots |

## What the report must contain

- **Header**: project, formats found, source language, target language(s), active traits, read scope, external docs noted, and agent environment (`local | cloud-hosted`).
- **Summary table**: counts per severity and the three additions with the best payoff.
- **Table inventory**: each table file, its columns, row count, and which of the expected columns are present.
- **One row as the translator sees it**, taken from a dialogue line, with the columns that exist. This single row usually makes the case better than the counts.
- **Shared lines**: strings spoken by more than one character, or by characters of both genders, with an example key.
- **Reference docs**: found / not found / external, path, and what the character sheet covers.
- **Variables**: whether every placeholder has an example value and the trait-appropriate metadata (plural/gender/countable/counter/particle).
- **Not checked**: what a person still has to judge, plus external docs if any.

## Tone

Write for the writers and designers who own the data. Facts, one-sentence reasons, smallest additions. Do not grade the writing. Do not assume how large the team is or what they already know; if a convention is standard in their tool (PO extracted comments, Yarn character prefixes), say so, since it is often already half in place.
