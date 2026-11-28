# Check catalog

Each check: **why it matters**, **what to look for** (grep patterns; use `rg` if available, `grep -rn` otherwise), **what is not a hit**, **severity**, **smallest fix**. Apply these together with the Source notes and active Target traits in `references/languages.md`.

Scan only files that can carry user-facing text: `*.cs *.cpp *.h *.gd *.ts *.tsx *.js *.jsx *.lua *.py *.csv *.tsv *.json *.po *.resx *.xml *.yaml *.yml *.ini *.md`. Skip `node_modules`, `Library`, `Temp`, `Intermediate`, `Saved`, `Binaries`, `.git`, `*.meta`, generated code, and third-party packages (say which ones you skipped).

Contents:

1. String concatenation with variables (Blocker)
2. Unnamed positional format arguments (Blocker)
3. Plurals, gender, counters, and particles (Blocker)
4. Hardcoded user-facing strings (High)
5. Locale fonts and glyph coverage (Medium / High)
6. Line breaking and source layout assumptions (Medium)
7. Encoding (Info / Medium)
8. Things a human must check (not gradable)

String table columns, reference docs, length limits in the table, and the variables sheet are covered by the companion skill `lockit-check`.

---

## 1. String concatenation with variables

**Why.** Word order differs across languages (e.g., SVO in English vs. SOV in Japanese and Korean). `"You are stunned by " + attacker` or `attacker + "にスタンされた"` splits a sentence into fragments that translators in other languages cannot reorder.

**Look for** user-facing string literals joined to variables or other strings:

```
# C# / C++ / JS / TS / Java
rg -n '"[^"]*"\s*\+\s*[A-Za-z_]' --type-add 'src:*.{cs,cpp,h,ts,tsx,js,jsx,java}' -t src . | rg -v 'Debug\.Log|UE_LOG|console\.|Console\.|print\(|\+ "/"|\+ "\\\\"'
rg -n '[A-Za-z_\)\]]\s*\+\s*"[^"]*"' -t src .
# GDScript / Python (str + var, % formatting handled in check 2)
rg -n '"[^"]*"\s*\+\s*[A-Za-z_]' -g '*.gd' -g '*.py' .
# String.Concat / string.Join used for sentences
rg -n 'String\.Concat\(|string\.Concat\(' -g '*.cs' .
```

**Not a hit:** path building (`dir + "/" + file`), log messages, debug output, identifiers, URLs, shader or asset names. The trailing `rg -v` above removes the obvious ones; read the rest by hand. Decide by whether a player can see the result. When unsure, list it under "needs review" rather than dropping it.

**Severity:** Blocker when the result is player-facing.

**Smallest fix:** one format string with named arguments and the whole sentence in one string entry. Unity: Smart Format `{attacker}`; Unreal: `FText::Format(LOCTEXT(...), Args)` with named args; Godot: `tr("...").format({"attacker": name})`; JS: a message-format library with named parameters.

## 2. Unnamed positional format arguments

**Why.** `%s sold %d %s to %s` fixes the order of the arguments. Target languages often require a different order, and the translator cannot change it. Numbered arguments (`{0}`, `%1$s`) can be reordered, so they are acceptable; named arguments are better because the translator can also tell what each slot is.

**Look for:**

```
# printf-style without position index
rg -n '%[sdifu]|%l?[dfs]' -g '*.{cs,cpp,h,gd,py,lua,js,ts}' . | rg -v '%[0-9]+\$'
# C# string interpolation on player-facing text
rg -n '\$"[^"]*\{[^}]+\}[^"]*"' -g '*.cs' .
# JS/TS template literals with expressions in UI text
rg -n '`[^`]*\$\{[^}]+\}[^`]*`' -g '*.{ts,tsx,js,jsx}' .
# string.Format / String.Format with numbered args (Info level)
rg -n 'tring\.Format\(' -g '*.cs' .
```

**Not a hit:** `%` in shader code, printf to logs, number formatting of a single value with no surrounding sentence (`{0:N0}` alone is fine).

**Severity:** Blocker for `%s`-style and interpolation in player-facing sentences. Info for numbered `{0}`.

**Smallest fix:** named placeholders (`{Protagonist} sold {Count} {Item} to {Merchant}`) and keep the sentence in the string table, not in code. C# interpolation (`$"..."`) evaluates at compile time and cannot be translated; move the sentence into the table and format at runtime.

## 3. Plurals, gender, counters, and particles

**Why.** Languages differ in how counts, nouns, and grammatical gender interact (see `references/languages.md` for `plural-gender` and `counters-particles`). Hand-rolled English plurals (`count == 1 ? "" : "s"`) break multi-category languages and counter languages; Japanese-source code often omits plural/gender plumbing altogether because Japanese nouns do not inflect.

**Look for:**

```
# Hand-rolled English plurals
rg -n '== ?1 ?\? ?"[^"]*" ?: ?"[^"]*s"' -g '*.{cs,cpp,h,ts,js,gd,py}' .
rg -n '"s" ?:|\? ?"" ?: ?"s"|"(s)"' -g '*.{cs,cpp,h,ts,js,gd,py}' .
rg -n '(count|num|n|qty|amount)\w*\s*\+\s*"' -i -g '*.{cs,cpp,h,ts,js,gd,py}' .
```
Also check whether formatted count/item strings in `source: ja` projects use a CLDR plural/gender API (Unity Smart Format `{count:plural:...}`, Unreal `{Count}|plural(...)` / `|gender(...)`, Godot `tr_n()`, ICU MessageFormat / `ngettext`) when `plural-gender` is active.

**Not a hit:** plural handled by a message-format library, or bare numbers shown without a noun (a numeric counter in a HUD).

**Severity:** Blocker if the sentence is built in code or lacks plural/gender support required by active target traits. (Metadata for counters, plurals, and gender in the string table is checked by `lockit-check`.)

**Smallest fix:** put the whole sentence with named placeholders in the table and route counts/gender through CLDR message-format rules. Record noun-specific counters, plurals, or gender in the variables sheet (`lockit-check`, check 5).

## 4. Hardcoded user-facing strings

**Why.** Text that lives in code never reaches the string table, so it never reaches the translator. It ships untranslated or gets patched at the last minute without context.

**Look for** string literals passed to UI text setters (and for `source: ja`, also run the Japanese-character literal grep in `references/languages.md`):

```
# Unity
rg -n '\.text\s*=\s*"' -g '*.cs' .
rg -n 'SetText\("' -g '*.cs' .
# Unreal
rg -n 'FText::FromString\("' -g '*.{cpp,h}' .
rg -n 'SetText\(FText::FromString' -g '*.{cpp,h}' .
# Godot
rg -n '\.text\s*=\s*"' -g '*.gd' .
rg -n '\bprint\("' -g '*.gd' . | rg -v 'push_warning|push_error'   # only if print() drives an in-game console
# Web
rg -n '>[A-Z][a-z]+[^<]{4,}<' -g '*.{tsx,jsx,html,vue}' .
```

**Not a hit:** `Debug.Log`, `UE_LOG`, editor-only tooling, strings that are already keys (`"UI_START_BUTTON"`), tests.

**Severity:** High.

**Smallest fix:** move the literal into the string table under a key and load it through the engine's localization API.

## 5. Locale fonts and glyph coverage

**Why.** Missing glyphs render boxes ("tofu"). Even when glyphs exist, a single shared font can show wrong regional shapes (e.g., Chinese vs. Japanese CJK forms) or miss accented Latin (`é`, `ü`, `ß`, `ñ`) and Cyrillic characters. See `references/languages.md` for the active target traits (`no-space-cjk`, `text-expansion`, `rtl`).

**Look for:**

Unity (TextMeshPro):
```
rg -l 'TMP_FontAsset|fallbackFontAssetTable' -g '*.asset' -g '*.cs' .
rg -n 'Noto ?Sans|FontAsset' -g '*.asset' -g '*.cs' -g '*.json' .
```
Check whether font assets are per-locale (an Asset Table keyed by locale) or one global font with fallbacks, and verify fallback order and glyph coverage for every target locale.

Unreal:
```
rg -n 'CompositeFont|DefaultFontFallback|SubTypefaces|Cultures' -g '*.cpp' -g '*.h' -g '*.ini' .
```
Check `DefaultGame.ini` / `DefaultEngine.ini` for `[Internationalization]` and composite font sub-typefaces per target culture.

Godot: theme font resources and `FontFile` / `FontVariation` fallbacks; verify font files cover all target scripts.

Web: `font-family` stacks and `:lang(...)` rules.

**Also:** check whether font license files are present (Noto is OFL; many commercial fonts restrict game embedding).

**Severity:** Medium (High if a required target script has no font coverage at all).

**Smallest fix:** assign locale-specific fonts (or locale-ordered fallback chains) covering all target scripts, such as Noto Sans / Noto Sans CJK per target locale.

## 6. Line breaking and source layout assumptions

**Why.** Line-breaking rules differ sharply by script (see `references/languages.md`):
- For `no-space-cjk` targets: space-only wrapping overflows, and naive character wrapping leaves punctuation (`。`, `、`, `」`) at the start of a line.
- For `text-expansion` targets: character-level wrapping (`ARBITRARY` / `break-all`) splits words mid-word, and hard `\n` breaks or full-width spacing from a Japanese source ruin Latin layout.
- For `source: ja`: also check vertical text, ruby/furigana markup, and character-count-based truncation or typewriter timing.

**Look for:**

Unity: `TMP_Text.enableWordWrapping`, `overflowMode`, `textWrappingMode`, `maxVisibleCharacters`; TMP's Kinsoku settings (`TMP_Settings` line-breaking rules); U+200B usage.
```
rg -n 'enableWordWrapping|textWrappingMode|overflowMode|maxVisibleCharacters|u200[Bb]|\\u200B' -g '*.cs' -g '*.asset' .
```
Unreal: `AutoWrapText`, `WrappingPolicy`, `ULineBreakIterator`, `bWrapWithInvalidatedCharacters`; ICU line breaking when culture is set.
```
rg -n 'AutoWrapText|WrappingPolicy|WrapTextAt|LineBreakIterator' -g '*.cpp' -g '*.h' .
```
Godot: `autowrap_mode` (`WORD` vs `WORD_SMART` vs `ARBITRARY`), `TextServer` line-breaking flags, `layout_direction` (for `rtl`).

Web: `word-break`, `overflow-wrap`, `line-break`, `writing-mode`, `dir`.

**Also:** are any UI text boxes fixed width with a hard character cap? (Whether the string table records `max_length` is checked by `lockit-check`, check 3.)

**Severity:** Medium.

**Smallest fix:** use locale-appropriate line breaking (ICU/UAX #14 with kinsoku for CJK; word-boundary wrap for Latin/Cyrillic), remove hard `\n` breaks from source dialogue where boxes can wrap, and document the wrapping rule in the lockit.

## 7. Encoding

**Why.** A string table saved as Shift_JIS, Windows-1252, or re-saved by a spreadsheet as non-UTF-8 silently corrupts non-ASCII text ("ã‚¢ã‚¤ãƒ†ãƒ" or broken diacritics). BOM handling differs across tools.

**Look for:** run `file` on string tables, or check for a BOM and non-UTF-8 bytes:
```
file path/to/strings.csv
rg -l --encoding none $'\xEF\xBB\xBF' path/to/strings.csv   # BOM present?
```
Check the engine's importer: Unity Localization CSV import expects UTF-8; Unreal PO files are UTF-8; note whether the project documents this anywhere.

**Severity:** Info if UTF-8 and documented; Medium if a table is not UTF-8 or the encoding is not stated.

**Smallest fix:** UTF-8 (with or without BOM, but pick one and write it down) for every table.

## 8. Things a human must check

List these in the report as "not checked by this skill" (tailor to active traits):

- Text baked into textures, sprites, or video (logos, signs, buttons drawn as images).
- Fixed-width UI elements that will clip under text expansion (`text-expansion`) or wide CJK glyphs (`no-space-cjk`).
- Voice lines and lip-sync constraints.
- Date, number, and currency formatting per locale.
- Locale-aware sorting of lists (collation).
- Input fields: IME composition (`no-space-cjk` / `ko`) or BiDi text entry (`rtl`).
- UI mirroring and directional icons (`rtl`).
- Tone, humor, and cultural references in the source text: that is the translator's job, but flagging lines with `notes` in the table helps.
