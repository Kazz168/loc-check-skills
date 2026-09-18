# Lockit checks

Six checks. Each: **why it matters for Japanese**, **what to look for**, **severity**, **smallest addition**. Use `rg` with an explicit path (`rg ... .`) so it does not wait on stdin when run by an agent.

Contents:

1. String table columns: speaker, listener, scene (High)
2. Shared lines and gender or register variants (Medium)
3. Length limits and UI references (Medium)
4. Reference docs: character voice sheet, glossary, world and scenario docs (High / Medium)
5. Variables sheet: every placeholder with an example and a counter or plural note (Medium)
6. Ordering and context in the export (High / Info)

---

## 1. String table columns

**Why.** A table with only `key, source` forces the translator to guess the speaker, the listener, and the situation for every line. Japanese needs all three to pick the pronoun, the verb ending, and the politeness level. The classic failure: a line written in party-member tone turns out to be addressed to a shopkeeper.

**Look for.** Open each table found in the workflow step and list its columns. Compare against:

| Column | What it holds | Why |
|---|---|---|
| `key` / `id` | stable identifier | everything else hangs on it |
| `source` | source text | |
| `speaker` | character id, or `system` | pronoun, verb ending, register |
| `listener` | character id, `player`, `group`, `none` | politeness level, second person |
| `scene` / `context` | scene id or a one-line situation | disambiguates "OK", "Fire", "Right", "Got it" |
| `notes` | developer intent, tone, references | "this is a joke", "quotes scene 3", "shouted" |

For formats without columns: PO files carry context in `#.` extracted comments and `msgctxt`; Unity tables carry per-entry metadata (a `Comment` metadata is often used for the actor); Yarn uses `Character: line`; Ink uses tags (`# speaker: Mina`); WML uses `speaker=` next to `message=`. Check whether the equivalent field is present and filled, not only whether the format allows it.

**Severity.** High if `speaker` or `listener` is absent or empty on dialogue lines. Medium if `scene` is absent. Info if `notes` is absent.

**Smallest addition.** Add `speaker`, `listener`, `scene` for new lines starting now. Backfill existing dialogue by scene, not by key order. If the format cannot hold columns, keep a sidecar sheet keyed by the same ids.

## 2. Shared lines and gender or register variants

**Why.** One string spoken by many characters (all guards, all shopkeepers) cannot have a single correct Japanese form when the speakers differ in gender, age, or role. The same applies to a line addressed to different listeners. Some pipelines already solve this with a variant convention (Wesnoth prefixes `female^` to unit names; some tables add a `variant` column); if the team has one, the translator needs to know.

**Look for.**
- Lines whose `speaker` is a class or group rather than a character (`guard`, `villager`, `merchant`, `system` used for dialogue).
- The same key referenced from several actors in dialogue data, or the same source text under several keys.
- Any existing variant convention (`female^`, `_f`, `_polite`, `variant` column, `msgctxt` used for gender).

```
rg -n 'speaker=\s*(guard|villager|soldier|unit|narrator)' -g '*.cfg' -g '*.csv' -g '*.json' .
rg -n 'female\^|_female|_male|\bvariant\b' -g '*.cfg' -g '*.csv' -g '*.po' -g '*.json' .
```

**Severity.** Medium. High if a large share of dialogue is spoken by unnamed groups.

**Smallest addition.** Mark shared lines in `notes` ("spoken by any guard, mixed gender"), and decide with the translator between a neutral register and per-gender variants. If a variant convention exists, document it in the lockit README.

## 3. Length limits and UI references

**Why.** Japanese uses fewer characters than English but each glyph is wider, and many UI boxes are sized for English. Without a limit the translator cannot know when a line will clip, and without a reference to the UI element they cannot see the box.

**Look for.** Columns `max_length`, `max_chars`, `limit`, `ui_element`, `screenshot`, `width`. In PO: `#.` comments that state a limit. In Unity: a `MaxLength` or comment metadata. Also whether the lockit includes screenshots or a build.

**Severity.** Medium for UI strings (menus, HUD, buttons, item names). Info for dialogue shown in a scrolling box.

**Smallest addition.** `max_length` for every string in a fixed box, and a folder of screenshots keyed by screen name. If limits are not known, say which strings are in fixed boxes so the translator can ask.

## 4. Reference docs

**Why.** A translator works from the table plus what the team wrote down. Four documents cover most of the guessing: a **character voice sheet**, a **glossary**, **world/setting docs**, and a **scenario/synopsis**. They are also exactly what an AI translation pipeline needs as context, so the work pays twice.

**Look for.**

```
rg -il 'character (sheet|bible|voice)|personality|speech style|first.person|register' -g '*.md' -g '*.txt' -g '*.csv' .
rg -il 'glossary|terminology|term list|proper nouns' -g '*.md' -g '*.txt' -g '*.csv' -g '*.xlsx' .
rg -il 'world ?(bible|setting|lore)|setting doc' -g '*.md' -g '*.txt' .
rg -il 'scenario|synopsis|plot summary|story outline|walkthrough' -g '*.md' -g '*.txt' .
```

Then open what you find and report:

| Document | Present | Covers |
|---|---|---|
| Character voice sheet | yes/no | first-person pronoun (if the writer has one in mind), how the character talks, how they talk to each other main character, one-line personality |
| Glossary | yes/no | proper nouns, UI terms, whether names have a decided reading (helps katakana; names written without short vowels vary a lot in katakana) |
| World / setting | yes/no | places, factions, technology level, tone of the world |
| Scenario / synopsis | yes/no | plot, who is who, what each scene is for |

**Severity.** High if the game has dialogue and no character voice sheet. Medium if no glossary. Info for the rest, unless the setting is unusual.

**Smallest addition.** A one-page character sheet for the three characters with the most lines: name, how they talk, how they talk to X, one-line personality. A glossary with a column for the decided reading of names. Do not write these as instructions to the translator; write the setting, and the translator will derive the rest.

## 5. Variables sheet

**Why.** `{Item}` can be filled by "sword" or "potion"; the Japanese counter differs (本 for swords, 個 for potions) and so does the particle. `{Name}` may be a player-typed name. A translator who sees `{Count} {Item}` with no examples cannot choose a form that works for all values.

**Look for.** A sheet or doc listing every placeholder with: name, type, example values, whether it can be plural, whether it is a countable noun (and its counter), whether it can be empty. In Unity Smart Format, check for plural forms in the source (`{count:plural:...}`); in gettext, `ngettext` usage; in Unreal, `|plural(...)`.

```
rg -o '\{[A-Za-z_][A-Za-z0-9_]*\}' -g '*.csv' -g '*.json' -g '*.po' -g '*.yarn' -g '*.ink' . | sort | uniq -c | sort -rn | head -40
rg -il 'variables|placeholders' -g '*.md' -g '*.csv' .
```

**Severity.** Medium. High if placeholders are common and no sheet exists.

**Smallest addition.** One sheet: `placeholder, example values, countable (y/n), counter word, can be empty`. Fill in the ten most frequent placeholders first (the `uniq -c` output above gives the list).

## 6. Ordering and context in the export

**Why.** A table exported sorted by key, or a PO file gathered in file order, scatters a conversation across the document. The translator loses the flow and translates each line as if it were alone.

**Look for.** Whether dialogue rows are in scene order; whether keys encode scene and line order (`D3-L12`); whether the export tool can emit context comments (`#.` in PO, `Comment` metadata in Unity, `notes` in CSV); whether a build or a video of each scene is included.

**Severity.** High if dialogue is sorted by key and no scene id exists. Info if scene order is preserved.

**Smallest addition.** Sort by `scene` then line order before export, or include a `scene` column so the translator can sort. Keep keys that encode order.
