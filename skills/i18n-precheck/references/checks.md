# Check catalog

Each check: **why it matters for Japanese**, **what to look for** (grep patterns; use `rg` if available, `grep -rn` otherwise), **what is not a hit**, **severity**, **smallest fix**.

Scan only files that can carry user-facing text: `*.cs *.cpp *.h *.gd *.ts *.tsx *.js *.jsx *.lua *.py *.csv *.tsv *.json *.po *.resx *.xml *.yaml *.yml *.ini *.md`. Skip `node_modules`, `Library`, `Temp`, `Intermediate`, `Saved`, `Binaries`, `.git`, `*.meta`, generated code, and third-party packages (say which ones you skipped).

Contents:

1. String concatenation with variables (Blocker)
2. Unnamed positional format arguments (Blocker)
3. Hand-rolled plurals and counters (Blocker)
4. Hardcoded user-facing strings (High)
5. Locale fonts (Medium)
6. Line breaking (Medium)
7. Encoding (Info / Medium)
8. Things a human must check (not gradable)

String table columns, reference docs, length limits in the table, and the variables sheet are covered by the companion skill `lockit-check`.

---

## 1. String concatenation with variables

**Why.** Japanese word order differs from English. `"You are stunned by " + attacker` cannot become a correct Japanese sentence, because in Japanese the attacker's name comes first and the verb comes last. The translator sees two fragments and cannot reorder them.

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

**Why.** `%s sold %d %s to %s` fixes the order of the arguments. A Japanese sentence needs a different order, and the translator cannot change it. Numbered arguments (`{0}`, `%1$s`) can be reordered, so they are acceptable; named arguments are better because the translator can also tell what each slot is.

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

## 3. Hand-rolled plurals and counters

**Why.** English has two plural forms. Arabic has six. Japanese has one form for nouns but attaches a **counter** to the noun (3 swords is "剣 3 本", not "剣 3 個"). Code that builds `count + " item" + (count == 1 ? "" : "s")` cannot be translated into either language. CLDR plural rules (used by ICU, Unity Localization Smart Format, and Unreal `FText::Format` with `{Count}|plural(...)`) handle this if the string table carries the noun, not the code.

**Look for:**

```
rg -n '== ?1 ?\? ?"[^"]*" ?: ?"[^"]*s"' -g '*.{cs,cpp,h,ts,js,gd,py}' .
rg -n '"s" ?:|\? ?"" ?: ?"s"|"(s)"' -g '*.{cs,cpp,h,ts,js,gd,py}' .
rg -n '(count|num|n|qty|amount)\w*\s*\+\s*"' -i -g '*.{cs,cpp,h,ts,js,gd,py}' .
```

**Not a hit:** plural handled by a message-format library, or numbers shown without a noun (a bare counter in a HUD).

**Severity:** Blocker if the sentence is built in code. (Whether the string table carries counter and plural metadata for countable items is checked by `lockit-check`.)

**Smallest fix:** put the whole sentence with named placeholders in the table and let the plural rules (CLDR) pick the form. The counter word for each countable item belongs in the variables sheet (`lockit-check`, check 5).

## 4. Hardcoded user-facing strings

**Why.** Text that lives in code never reaches the string table, so it never reaches the translator. It ships in English or gets patched at the last minute without context.

**Look for** string literals passed to UI text setters:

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

## 5. Locale fonts

**Why.** A font without Japanese glyphs shows boxes ("tofu"). A single pan-CJK font shows Chinese-style glyph shapes to Japanese players for characters like 直, 骨, 令, 角, 刃, which reads as "slightly off". Each locale needs its own font or a fallback chain that puts the right font first.

**Look for:**

Unity (TextMeshPro):
```
rg -l 'TMP_FontAsset|fallbackFontAssetTable' -g '*.asset' -g '*.cs' .
rg -n 'Noto ?Sans ?CJK|NotoSansJP|NotoSansCJKjp' -g '*.asset' -g '*.cs' -g '*.json' .
```
Check whether font assets are per-locale (an Asset Table keyed by locale) or one global font with fallbacks. Check that the JP font is listed before SC/TC/KR in any fallback chain used for Japanese.

Unreal:
```
rg -n 'CompositeFont|DefaultFontFallback|SubTypefaces|Cultures' -g '*.cpp' -g '*.h' -g '*.ini' .
```
Check `DefaultGame.ini` / `DefaultEngine.ini` for `[Internationalization]` and the composite font's sub-typeface for `ja`.

Godot: theme font resources and `FontFile` fallbacks; check for a JP font file in the project.

Web: `font-family` stacks and `:lang(ja)` rules.

**Also:** is the font's license file present (Noto is OFL; some Japanese fonts are not free for games)?

**Severity:** Medium (High if no CJK font at all and Japanese is planned).

**Smallest fix:** add Noto Sans CJK JP (or Noto Sans JP) as the Japanese font, selected per locale, before any other CJK font in the chain.

## 6. Line breaking

**Why.** Most engines break lines at the last space before the edge. Japanese has no spaces between words, so the default either never breaks (one long line that overflows) or breaks between any two characters (leaving 。 or 、 at the start of a line, which is wrong). Three workable options: (a) support zero-width space (U+200B) and ask the translator to insert them at good break points; (b) set strict character limits per element and check them; (c) switch the text component to a line-breaking mode that follows Unicode rules (UAX #14 / ICU). Whichever is chosen, tell the translator, because it changes how they write.

**Look for:**

Unity: `TMP_Text.enableWordWrapping`, `overflowMode`, `textWrappingMode`; whether any text asset or code inserts `​`; TMP's Kinsoku settings (`TMP_Settings` line-breaking rules: leading/following characters).
```
rg -n 'enableWordWrapping|textWrappingMode|overflowMode|u200[Bb]|\\u200B' -g '*.cs' -g '*.asset' .
```
Unreal: `AutoWrapText`, `WrappingPolicy`, `ULineBreakIterator`, `bWrapWithInvalidatedCharacters`; ICU line breaking is available when the culture is set.
```
rg -n 'AutoWrapText|WrappingPolicy|WrapTextAt|LineBreakIterator' -g '*.cpp' -g '*.h' .
```
Godot: `autowrap_mode` (use `WORD_SMART` or `ARBITRARY` for CJK), `TextServer` line-breaking flags.

Web: `word-break`, `overflow-wrap`, `line-break: strict`.

**Also:** are any UI text boxes fixed width with a hard character cap? (Whether the string table records a `max_length` per string is checked by `lockit-check`, check 3.)

**Severity:** Medium.

**Smallest fix:** decide between (a), (b), (c) above and write the decision in the lockit so the translator knows how to write.

## 7. Encoding

**Why.** A string table saved as Shift_JIS, or a CSV opened and re-saved by a spreadsheet as non-UTF-8, silently turns Japanese into "ã‚¢ã‚¤ãƒ†ãƒ". BOM handling differs across tools.

**Look for:** run `file` on string tables, or check for a BOM and non-UTF-8 bytes:
```
file path/to/strings.csv
rg -l --encoding none $'\xEF\xBB\xBF' path/to/strings.csv   # BOM present?
```
Check the engine's importer: Unity Localization CSV import expects UTF-8; Unreal PO files are UTF-8; note whether the project documents this anywhere.

**Severity:** Info if UTF-8 and documented; Medium if a table is not UTF-8 or the encoding is not stated.

**Smallest fix:** UTF-8 (with or without BOM, but pick one and write it down) for every table.

## 8. Things a human must check

List these in the report as "not checked by this skill":

- Text baked into textures, sprites, or video (logos, signs, buttons drawn as images).
- Fixed-width UI elements that will clip when Japanese glyphs are wider than Latin.
- Voice lines and lip-sync constraints.
- Date, number, and currency formatting per locale.
- Sorting of lists that will contain Japanese (collation).
- Whether input fields accept IME composition (Japanese text entry).
- Tone, humor, and cultural references in the source text: that is the translator's job, but flagging lines with `notes` in the table helps.
