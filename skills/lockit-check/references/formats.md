# Table and dialogue formats

What each format can carry, and where speaker, listener, scene, and notes go if the team keeps using it.

| Format | Where context goes | Notes |
|---|---|---|
| CSV / TSV / XLSX | extra columns | the simplest. Add `speaker, listener, scene, max_length, notes` |
| gettext PO / POT | `#.` extracted comments (from source comments), `msgctxt` for disambiguation, `#:` reference | Wesnoth, 0 A.D., many C++/C games. `msgctxt` is also usable for gender variants. `ngettext` gives plural forms per CLDR |
| Unity Localization StringTable | per-entry metadata (Comment, custom metadata classes), shared data across locales | Unity Open Project 1 stores the actor in a `Comment` metadata and parses it back in code |
| Unreal `.manifest` / `.archive`, PO export | source comment next to `LOCTEXT` becomes the PO `#.` comment; namespace and key | put `speaker=... listener=...` in the source comment; the gatherer exports it |
| Godot CSV / `.translation` | one column per locale; no context columns in the import format | keep a sidecar CSV with the same keys for context |
| Yarn Spinner `.yarn` | `Character: line` prefix; `#line:` tags; node titles as scene | speaker is present by convention; listener is not |
| Ink `.ink` | tags (`# speaker: Mina`), knot and stitch names as scene | tags are free-form; check that they are used consistently |
| Ren'Py `.rpy` | character objects (`m "line"`), label names as scene | speaker present; listener is not |
| Wesnoth WML `.cfg` | `speaker=`, `message= _ "..."`, `female^` prefix for female variants of unit names | listener is implicit (the scenario) |
| Custom JSON / YAML | fields | check that a speaker field exists and is filled, not just present in the schema |

## What "filled" means

A column that exists but is empty on most dialogue rows counts as missing. Report the fill rate for `speaker` and `listener` on dialogue rows (rows whose key or file marks them as dialogue rather than UI).

## Readings and official spellings for names

- **`en -> ja`:** A glossary column with the decided reading of each proper noun reduces katakana variation, especially for names whose written form omits short vowels.
- **`ja -> overseas`:** A glossary column with the official romanization/English spelling and any kanji meaning or wordplay note tells translators whether to transliterate or localize the name.

Treat this as Info: it is helpful, not a requirement, and the reading or official spelling is the team's decision, not the translator's.
