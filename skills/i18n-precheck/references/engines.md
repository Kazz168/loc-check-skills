# Engine notes

Where the relevant settings and APIs live, so the check results point to the right fix. Read the section for the engine found in the map step.

## Unity (C#)

- **Localization package** (`com.unity.localization`): String Tables under `Assets/**/*.asset` with `StringTableCollection`; CSV import/export via the package. **Smart Format** supports named placeholders `{name}` and plural forms `{count:plural:one item|{} items}` using CLDR rules. Prefer Smart Format over `string.Format` and over C# interpolation, which cannot be localized.
- **Asset Tables** map assets (including `TMP_FontAsset`) per locale. This is the intended way to assign a Japanese font only for `ja`.
- **TextMeshPro**: font assets need the Japanese glyph set (dynamic atlases work but check the source font has the glyphs). Fallback chain: `TMP_Settings > Fallback Font Assets`. Line breaking: `TMP_Settings > Line Breaking for Asian Languages` holds leading/following character rules (kinsoku); enable and keep the defaults, which put 。、」 in the "cannot start a line" set.
- **Common tutorial pattern to flag**: `label.text = "Score: " + score;` (check 1), `$"You have {n} coins"` (check 2).

## Unreal (C++ / Blueprint)

- **FText** is localizable; **FString** is not. `FText::FromString("...")` on player-facing text bypasses localization (check 4). Use `LOCTEXT` / `NSLOCTEXT` and `FText::Format` with **named arguments** (`FFormatNamedArguments`) rather than `FText::Format` with ordered `{0}` only.
- **Plural and gender**: `FText::Format` supports `{Count}|plural(one=item,other=items)` and `|gender(...)`; the rules follow the active culture (CLDR).
- **Localization Dashboard** gathers text into `.manifest`/`.archive`, exports PO. The PO file has no speaker/listener columns by itself: the team must supply that context separately (a sheet keyed by the same namespace/key), or put it in the source comment (`/* speaker=..., listener=... */` next to `LOCTEXT`, which the gatherer exports as comments).
- **Fonts**: `Composite Font` (font asset with `Default` and `Sub-Typefaces` per culture/character range). Add a `ja` sub-typeface with a Japanese font; check `DefaultEngine.ini` `[Internationalization]` cultures.
- **Line breaking**: Slate uses ICU line-break iterators when `AutoWrapText` is on and the culture is set; check `WrappingPolicy` (`DefaultWrapping` vs `AllowPerCharacterWrapping`). Zero-width space is honored.
- **Common pattern to flag**: `FString::Printf(TEXT("%s picked up %d %s"), ...)` shown in UI (checks 1 and 2).

## Godot (GDScript / C#)

- `tr("KEY")` and `.translation` resources (imported from CSV with one column per locale). `tr_n()` handles plurals by locale. For placeholders use `tr("KEY").format({"name": value})` with named keys, not `%s`.
- CSV translations: header `keys, en, ja, ...`; there is no speaker/listener column in the format. Keep a separate context sheet keyed by the same key, or put context in a `notes` column that the importer ignores.
- **Fonts**: `FontFile` resources; add a Japanese font and set it in the Theme for `ja`, or use `FontVariation` fallbacks. **Line breaking**: `Label.autowrap_mode = TextServer.AUTOWRAP_WORD_SMART` (or `ARBITRARY`) handles CJK; the default `WORD` breaks only at spaces.

## Web (TypeScript / JavaScript)

- Use a message-format library (ICU MessageFormat via `intl-messageformat`, `i18next` with ICU plugin, `FormatJS`). Template literals with `${}` in UI strings are the web equivalent of C# interpolation (check 2).
- `Intl.PluralRules('ja')` returns only `other`; the counter word must come from the message, not code.
- CSS: `:lang(ja) { font-family: "Noto Sans JP", sans-serif; line-break: strict; word-break: normal; overflow-wrap: anywhere; }`.

## CLDR plural categories (for the report)

| Locale | Categories |
|---|---|
| en | one, other |
| ar | zero, one, two, few, many, other |
| ja, zh, ko | other |

Japanese has one category but attaches a **counter** to the counted noun (本, 個, 人, 匹, 枚...). The counter depends on the noun, so the string table needs to carry either the full sentence with the noun, or a metadata column naming the counter for each countable item.
