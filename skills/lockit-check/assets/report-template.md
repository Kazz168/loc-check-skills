# Lockit Check Report

Project: `<repo or folder name>`
Direction: `<source>` -> `<targets>` (Active traits: `<e.g. text-expansion, plural-gender, register-heavy>`)
Formats found: `<CSV / PO / Unity StringTable / Yarn / ...>`
Read: `<date>` · `<N>` table files, `<M>` dialogue rows (sampled: `<yes/no, how>`) · Docs folder: `<path or none>`
External lockit / docs: `<none | e.g. character sheet and glossary in Notion (not checked)>`
Agent: `<local | cloud-hosted>` (files were read, nothing was uploaded by this skill)

## Summary

| Severity | Count |
|---|---|
| High | 0 |
| Medium | 0 |
| Info | 0 |

**Three additions with the best payoff**

1. `<e.g. add speaker and listener columns to dialogue.csv>`
2. `<e.g. one-page character voice sheet for the top 3 characters>`
3. `<e.g. variables sheet for the 10 most frequent placeholders>`

## Table inventory

| File | Rows | Columns present | Missing |
|---|---|---|---|
| `path` | 0 | `key, source` | `speaker, listener, scene, max_length, notes` |

## One dialogue row as the translator sees it

| key | source |
|---|---|
| `DLG_0042` | `"<example line from table>"` |

Missing here: who says it, to whom, and in what scene. Explain in one sentence why this forces guessing for the active target language(s).

## Shared lines and variants

`<count>` lines spoken by a group or by characters of both genders. Example: `<key>` (`<speaker group>`).
Existing variant convention: `<none | female^ prefix | msgctxt | variant column>`.

## Length limits and UI references

`max_length` present on `<n>` of `<m>` UI strings (unit stated: `<yes/no>`). Screenshots: `<yes/no>`.

## Reference docs

| Document | Status | Path | Covers |
|---|---|---|---|
| Character voice sheet | `<found / missing / external>` | | |
| Glossary | `<found / missing / external>` | | readings (`en->ja`) or official romanization/wordplay (`ja->overseas`): yes/no |
| World / setting | `<found / missing / external>` | | |
| Scenario / synopsis | `<found / missing / external>` | | |

## Variables

Placeholders found: `<n>` distinct. Most frequent: `{Item}` (`<count>`), `{Name}`, `{Count}`.
Variables sheet: `<yes/no/external>`. Missing examples or trait metadata (`plural`/`gender`/`counter`/`particle`) for: `<list>`.

## Ordering and context in the export

Dialogue order: `<scene order | key order>`. Context comments in export: `<yes/no>`.

## Not checked (needs a person)

- Code and engine settings (string concatenation, fonts, line breaking): run `i18n-precheck`
- External docs or tables kept outside the repository (if any)
- Whether the docs are current with the script
- Whether shared lines are intentional
- Which names need a decided reading or official romanization
- Tone, humor, and wordplay in the source text
