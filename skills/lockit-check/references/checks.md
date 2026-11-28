# Lockit checks

Six checks. Each: **why it matters**, **what to look for**, **severity**, **smallest addition**. Apply these together with the Source notes and active Target traits in `references/languages.md`. Use `rg` with an explicit path (`rg ... .`) so it does not wait on stdin when run by an agent.

Contents:

1. String table columns: speaker, listener, scene (High)
2. Shared lines and gender or register variants (Medium)
3. Length limits and UI references (Medium)
4. Reference docs: character voice sheet, glossary, world and scenario docs (High / Medium)
5. Variables sheet: every placeholder with examples and language-specific metadata (Medium)
6. Ordering and context in the export (High / Info)

---

## 1. String table columns

**Why.** A table with only `key, source` forces the translator to guess the speaker, the listener, and the situation for every line. For `register-heavy` targets (`ja`, `ko`, EFIGS T/V), these decide pronouns, verb endings, and politeness. For `source: ja`, Japanese routinely omits subjects and objects ("好きだよ", "壊れた"), so without speaker/listener/scene the translator must guess who did what to whom.

**Look for.** Open each table found in the workflow step and list its columns. Compare against:

| Column | What it holds | Why |
|---|---|---|
| `key` / `id` | stable identifier | everything else hangs on it |
| `source` | source text | |
| `speaker` | character id, or `system` | voice, pronoun, verb ending, register, omitted subject |
| `listener` | character id, `player`, `group`, `none` | politeness level, second person (`tu`/`vous`, 敬語), omitted object |
| `scene` / `context` | scene id or a one-line situation | disambiguates short lines ("OK", "Fire", "いいよ", "任せて") |
| `notes` | developer intent, tone, references | "this is a joke", "quotes scene 3", "shouted", "subject is the sword" |

For formats without columns: PO files carry context in `#.` extracted comments and `msgctxt`; Unity tables carry per-entry metadata (a `Comment` metadata is often used for the actor); Yarn uses `Character: line`; Ink uses tags (`# speaker: Mina`); WML uses `speaker=` next to `message=`. Check whether the equivalent field is present and filled, not only whether the format allows it.

**Severity.** High if `speaker` or `listener` is absent or empty on dialogue lines. Medium if `scene` is absent. Info if `notes` is absent.

**Smallest addition.** Add `speaker`, `listener`, `scene` for new lines starting now. Backfill existing dialogue by scene, not by key order. If the format cannot hold columns, keep a sidecar sheet keyed by the same ids.

## 2. Shared lines and gender or register variants

**Why.** One string spoken by many characters (all guards, all shopkeepers) or addressed to different listeners cannot have a single correct form when speakers or listeners differ in gender, age, or role. This affects `register-heavy` targets (`ja`, `ko`, EFIGS T/V) and `plural-gender` targets (adjectives/participles in French, German, Spanish, Russian, Arabic). Some pipelines already solve this with a variant convention (Wesnoth prefixes `female^` to unit names; some tables add a `variant` column); if the team has one, the translator needs to know.

**Look for.**
- Lines whose `speaker` is a class or group rather than a character (`guard`, `villager`, `merchant`, `兵士`, `村人`, `system` used for dialogue).
- The same key referenced from several actors in dialogue data, or the same source text under several keys.
- Any existing variant convention (`female^`, `_f`, `_polite`, `variant` column, `msgctxt` used for gender).

```
rg -n 'speaker=\s*(guard|villager|soldier|unit|narrator)' -g '*.cfg' -g '*.csv' -g '*.json' .
rg -n 'female\^|_female|_male|\bvariant\b' -g '*.cfg' -g '*.csv' -g '*.po' -g '*.json' .
```

**Severity.** Medium. High if a large share of dialogue is spoken by unnamed groups.

**Smallest addition.** Mark shared lines in `notes` ("spoken by any guard, mixed gender"), and decide with the translator between a neutral form and per-gender/per-register variants. If a variant convention exists, document it in the lockit README.

## 3. Length limits and UI references

**Why.** Without a length limit and UI reference, translators cannot tell when a string will clip. For `text-expansion` targets (`ja -> en/de/fr/ru`), translated strings expand 1.5x–2.5x; for `no-space-cjk` targets (`en -> ja/zh`), glyphs are wider than Latin. Also check for hard `\n` breaks in `source: ja` tables, which break word wrapping in Latin/Cyrillic targets.

**Look for.** Columns `max_length`, `max_chars`, `limit`, `ui_element`, `screenshot`, `width`. In PO: `#.` comments that state a limit. In Unity: a `MaxLength` or comment metadata. Check whether the unit (characters vs. pixel width vs. lines) is stated, and whether screenshots or a build are included.

**Severity.** Medium for UI strings (menus, HUD, buttons, item names) or hard `\n` in `source: ja` dialogue. Info for dialogue shown in a scrolling box.

**Smallest addition.** `max_length` (with its unit) for every string in a fixed box, and a folder of screenshots keyed by screen name. If limits are not known, say which strings are in fixed boxes so the translator can ask.

## 4. Reference docs

**Why.** A translator works from the table plus what the team wrote down. Four documents cover most of the guessing: a **character voice sheet**, a **glossary**, **world/setting docs**, and a **scenario/synopsis**. They are also what an AI translation pipeline needs as context, so the work pays twice.

**Look for.**

```
rg -il 'character (sheet|bible|voice)|personality|speech style|first.person|register|キャラ(クター)?(設定|口調|シート)|一人称|語尾' -g '*.md' -g '*.txt' -g '*.csv' .
rg -il 'glossary|terminology|term list|proper nouns|用語集|固有名詞|対訳' -g '*.md' -g '*.txt' -g '*.csv' -g '*.xlsx' .
rg -il 'world ?(bible|setting|lore)|setting doc|世界観|設定資料' -g '*.md' -g '*.txt' .
rg -il 'scenario|synopsis|plot summary|story outline|walkthrough|シナリオ|あらすじ|プロット' -g '*.md' -g '*.txt' .
```

If the user indicated that some reference docs live outside the repo (e.g., Notion, Google Sheets), mark them as `external (not checked)` rather than `missing`.

Then open what you find and report:

| Document | Status | Covers |
|---|---|---|
| Character voice sheet | found / missing / external | personality, age, social role, how the character talks, and how they address each other main character (`source: ja` needs personality/role, not just Japanese endings; `en -> ja` benefits from first-person pronoun/register) |
| Glossary | found / missing / external | proper nouns, UI terms; decided readings (`en -> ja` for katakana) or official romanization and wordplay/kanji-intent notes (`ja -> overseas`) |
| World / setting | found / missing / external | places, factions, technology level, tone of the world |
| Scenario / synopsis | found / missing / external | plot, who is who, what each scene is for |

**Severity.** High if the game has dialogue and no character voice sheet (and none is kept externally). Medium if no glossary. Info for the rest, unless the setting is unusual.

**Smallest addition.** A one-page character sheet for the three characters with the most lines: name, personality/role, how they talk, how they talk to X. A glossary with a column for decided readings (`en -> ja`) or official romanization/localization notes (`ja -> overseas`). Write the setting, and let the translator derive the target-language expression.

## 5. Variables sheet

**Why.** A translator who sees `{Count} {Item}` or `{Name}` with no examples cannot choose a form that works for all values. What metadata is needed depends on active target traits (see `references/languages.md`):
- `counters-particles`: counter words (`本`, `個`, `枚`) for `ja`/`zh`, batchim-aware particle handling for `ko`.
- `plural-gender`: singular/plural, countable/uncountable, grammatical gender (for EFIGS/Russian/Arabic agreement), and sentence-initial capitalization.

**Look for.** A sheet or doc listing every placeholder with: name, type, example values, whether it can be empty, plus the trait-relevant grammatical fields. In Unity Smart Format, check for plural/choose forms (`{count:plural:...}`); in gettext, `ngettext` usage; in Unreal, `|plural(...)` / `|gender(...)`.

```
rg -o '\{[A-Za-z_][A-Za-z0-9_]*\}' -g '*.csv' -g '*.json' -g '*.po' -g '*.yarn' -g '*.ink' . | sort | uniq -c | sort -rn | head -40
rg -il 'variables|placeholders|変数|プレースホルダ' -g '*.md' -g '*.csv' .
```

**Severity.** Medium. High if placeholders are common and no sheet exists (and none is kept externally).

**Smallest addition.** One sheet listing `placeholder, example values, can be empty` plus the columns needed by active target traits (`countable / counter word` for `counters-particles`; `plural / gender / capitalization` for `plural-gender`). Fill in the ten most frequent placeholders first (the `uniq -c` output above gives the list).

## 6. Ordering and context in the export

**Why.** A table exported sorted by key, or a PO file gathered in file order, scatters a conversation across the document. The translator loses the flow and translates each line as if it were alone.

**Look for.** Whether dialogue rows are in scene order; whether keys encode scene and line order (`D3-L12`); whether the export tool can emit context comments (`#.` in PO, `Comment` metadata in Unity, `notes` in CSV); whether a build or a video of each scene is included.

**Severity.** High if dialogue is sorted by key and no scene id exists. Info if scene order is preserved.

**Smallest addition.** Sort by `scene` then line order before export, or include a `scene` column so the translator can sort. Keep keys that encode order.
