# Lockit Check Report

Project: `<repo or folder name>`
Formats found: `<CSV / PO / Unity StringTable / Yarn / ...>`
Read: `<date>` · `<N>` table files, `<M>` dialogue rows (sampled: `<yes/no, how>`) · Docs folder: `<path or none>`
Agent: `<local | cloud-hosted>` (files were read, nothing was uploaded by this skill)

## Summary

| Severity | Count |
|---|---|
| High | 0 |
| Medium | 0 |
| Info | 0 |

**Three additions with the best payoff**

1. `<e.g. add speaker and listener columns to dialogue.csv>`
2. `<e.g. one-page character voice sheet for Mina, Mark, Jake>`
3. `<e.g. variables sheet for the 10 most frequent placeholders>`

## Table inventory

| File | Rows | Columns present | Missing |
|---|---|---|---|
| `path` | 0 | `key, source` | `speaker, listener, scene, max_length, notes` |

## One dialogue row as the translator sees it

| key | source |
|---|---|
| `DLG_0042` | "Got it." |

Missing here: who says it, to whom, in what scene. In Japanese this line has at least four plausible renderings depending on those three facts.

## Shared lines and variants

`<count>` lines spoken by a group or by characters of both genders. Example: `<key>` (`<speaker group>`).
Existing variant convention: `<none | female^ prefix | msgctxt | variant column>`.

## Length limits and UI references

`max_length` present on `<n>` of `<m>` UI strings. Screenshots: `<yes/no>`.

## Reference docs

| Document | Present | Path | Covers |
|---|---|---|---|
| Character voice sheet | | | |
| Glossary | | | reading column for names: yes/no |
| World / setting | | | |
| Scenario / synopsis | | | |

## Variables

Placeholders found: `<n>` distinct. Most frequent: `{Item}` (`<count>`), `{Name}`, `{Count}`.
Variables sheet: `<yes/no>`. Missing examples for: `<list>`.

## Ordering and context in the export

Dialogue order: `<scene order | key order>`. Context comments in export: `<yes/no>`.

## Not checked (needs a person)

- Whether the docs are current with the script
- Whether shared lines are intentional
- Which names need a decided reading
- Tone and humor in the source text
