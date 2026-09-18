---
name: lockit-check
description: Review the localization kit (the "lockit") of a game before it goes to a translator or an AI translation pipeline - string tables, dialogue data, glossary, character voice sheet, world and scenario docs, variables sheet. Reports which context a Japanese translator would be missing (speaker, listener, scene, length limits, counters, gender variants) and the smallest additions that fix it. Use this skill whenever someone asks to "check the lockit", "review the string table", "is our dialogue data ready for translation", "what does the translator need from us", "audit narrative data for localization", or mentions loc kit, string table columns, character sheets, or translator context. Read-only. Produces a Markdown report. Companion to i18n-precheck, which covers code and engine settings.
---

# Lockit Check

Review what a translator would receive and report what is missing. The lockit is everything that travels with the strings: the table itself, the dialogue data, and the reference documents. This skill does not read game code; that is `i18n-precheck`.

The premise: a translator, human or machine, can only translate what the lockit shows them. In Japanese, the verb ending, the first-person pronoun, and the politeness level all depend on who is speaking, to whom, and where. If the table does not say, the translator guesses. Guesses are where most Japanese localization complaints come from.

## Ground rules

- **Read-only.** Never edit the tables or the docs. Write only the report.
- **Local only.** Read files in the working directory. Do not send content anywhere. If the agent is cloud-hosted, say so at the top of the report; unreleased story text may not belong in it.
- **Report, don't rewrite.** Say what is missing, why it matters for Japanese in one sentence, and the smallest addition. Do not propose new story content, names, or lines.
- **Say what you did not read.** If a table has thousands of rows, sample by scene and state the sample.

## Workflow

1. **Find the lockit** (a few minutes):
   - String tables: `.csv`, `.tsv`, `.xlsx`, `.json`, `.po`/`.pot`, `.resx`, Unity Localization `StringTable` assets, Unreal `.manifest`/`.archive`/PO exports, Godot `.csv`/`.translation`, dialogue formats (Yarn `.yarn`, Ink `.ink`, Ren'Py `.rpy`, Wesnoth WML `.cfg`, custom JSON/YAML).
   - Dialogue data separate from the table: ScriptableObjects, JSON with actor fields, spreadsheet exports.
   - Reference docs: glossary, character sheet, world/setting docs, scenario/synopsis, variables sheet. Look in `docs/`, `design/`, `loc/`, `localization/`, `narrative/`, `wiki/`, and the repo root.
2. **Read `references/checks.md`** and run all six checks.
3. **Read `references/formats.md`** for what each table format can and cannot carry (PO has `#.` comments and `msgctxt`; Unity tables have per-entry metadata; Yarn has `Character:` prefixes; WML has `speaker=`), so the fix you propose fits the format the team already uses.
4. **Write the report** with `assets/report-template.md`. One file: `lockit-check-report.md` in the working directory or a path the user gives.
5. **Say what still needs a person**: whether the docs are current, whether shared lines are intentional, which names need a decided reading.

## Severity

| Level | Meaning | Typical findings |
|---|---|---|
| **High** | The translator will guess on most dialogue lines | No speaker or listener on dialogue; no character voice sheet; lines sorted by key instead of scene |
| **Medium** | The translator will guess on some lines, or ship overflow | No `max_length` on UI strings; shared lines with no gender or register variant; no glossary; no variables sheet |
| **Info** | Works, but a cheaper habit exists | No `notes` column; glossary without readings for names; no screenshots |

## What the report must contain

- **Summary table**: counts per severity and the three additions with the best payoff.
- **Table inventory**: each table file, its columns, row count, and which of the expected columns are present.
- **One row as the translator sees it**, taken from a dialogue line, with the columns that exist. This single row usually makes the case better than the counts.
- **Shared lines**: strings spoken by more than one character, or by characters of both genders, with an example key.
- **Reference docs**: found / not found, path, and what the character sheet covers.
- **Variables**: whether every placeholder has an example value and a note on what can fill it.
- **Not checked**: what a person still has to judge.

## Tone

Write for the writers and designers who own the data. Facts, one-sentence reasons, smallest additions. Do not grade the writing. Do not assume how large the team is or what they already know; if a convention is standard in their tool (PO extracted comments, Yarn character prefixes), say so, since it is often already half in place.
