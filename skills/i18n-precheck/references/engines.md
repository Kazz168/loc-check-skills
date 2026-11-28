# Engine notes

Where the relevant settings and APIs live, so the check results point to the right fix. Read the section for the engine found in the map step.

## Unity (C#)

- **Localization package** (`com.unity.localization`): String Tables under `Assets/**/*.asset` with `StringTableCollection`; CSV import/export via the package. **Smart Format** supports named placeholders `{name}`, plural forms `{count:plural:one item|{} items}`, and `choose` selectors using CLDR rules. Prefer Smart Format over `string.Format` and over C# interpolation, which cannot be localized.
- **Asset Tables** map assets (including `TMP_FontAsset`) per locale. Use this to assign locale-specific fonts (`ja`, `zh-Hans`, `zh-Hant`, `ko`, Latin/Cyrillic, RTL) rather than relying on one global font.
- **TextMeshPro**: check glyph coverage for every target script (CJK, accented Latin, Cyrillic, Arabic). Fallback chain: `TMP_Settings > Fallback Font Assets`. Line breaking: `TMP_Settings > Line Breaking for Asian Languages` holds leading/following character rules (kinsoku); keep enabled for CJK, and ensure word wrapping is enabled for Latin/Cyrillic. For RTL targets, check `isRightToLeftText` or an RTL shaper (e.g., RTLTMPro).
- **Common tutorial pattern to flag**: `label.text = "Score: " + score;` (check 1), `$"You have {n} coins"` or `$"{n}個のアイテム"` (check 2/3).

## Unreal (C++ / Blueprint)

- **FText** is localizable; **FString** is not. `FText::FromString("...")` on player-facing text bypasses localization (check 4). Use `LOCTEXT` / `NSLOCTEXT` and `FText::Format` with **named arguments** (`FFormatNamedArguments`) rather than ordered `{0}` only.
- **Plural and gender**: `FText::Format` supports `{Count}|plural(one=item,other=items)` and `|gender(...)`; the rules follow the active culture (CLDR).
- **Localization Dashboard** gathers text into `.manifest`/`.archive`, exports PO. The PO file has no speaker/listener columns by itself: supply that context separately (a sheet keyed by the same namespace/key), or put it in the source comment (`/* speaker=..., listener=... */` next to `LOCTEXT`, which the gatherer exports as comments).
- **Fonts**: `Composite Font` (font asset with `Default` and `Sub-Typefaces` per culture/character range). Add sub-typefaces per target culture (`ja`, `zh-Hans`, `ko`, etc.) and check `DefaultEngine.ini` `[Internationalization]` cultures.
- **Line breaking**: Slate uses ICU line-break iterators when `AutoWrapText` is on and the culture is set; check `WrappingPolicy` (`DefaultWrapping` vs `AllowPerCharacterWrapping` — avoid per-character wrap for Latin/Cyrillic). Zero-width space is honored. Slate supports BiDi shaping for RTL cultures.
- **Common pattern to flag**: `FString::Printf(TEXT("%s picked up %d %s"), ...)` shown in UI (checks 1 and 2).

## Godot (GDScript / C#)

- `tr("KEY")` and `.translation` resources (imported from CSV with one column per locale). `tr_n()` handles plurals by locale. For placeholders use `tr("KEY").format({"name": value})` with named keys, not `%s`.
- CSV translations: header `keys, en, ja, ...`; there is no speaker/listener column in the format. Keep a separate context sheet keyed by the same key, or put context in a `notes` column that the importer ignores.
- **Fonts**: `FontFile` resources per locale or `FontVariation` fallbacks covering every target script. **Line breaking**: `Label.autowrap_mode = TextServer.AUTOWRAP_WORD_SMART` handles both Latin word boundaries and CJK; avoid `ARBITRARY` for Latin/European targets and avoid `WORD` alone for CJK. For RTL targets, ensure `TextServerAdvanced` and `Control.layout_direction` are configured.

## Web (TypeScript / JavaScript)

- Use a message-format library (ICU MessageFormat via `intl-messageformat`, `i18next` with ICU plugin, `FormatJS`). Template literals with `${}` in UI strings are the web equivalent of C# interpolation (check 2).
- Use `Intl.PluralRules` / ICU `plural` and `select` for counts and gender; do not branch on `count === 1` in JS.
- CSS: use `:lang(...)` rules for per-locale `font-family` and wrapping (`:lang(ja) { line-break: strict; word-break: normal; overflow-wrap: anywhere; }`; avoid `word-break: break-all` for Latin/Cyrillic). Use `dir="rtl"` and logical properties (`margin-inline-start`) for RTL targets.

## CLDR plural categories (for the report)

| Locale | Categories |
|---|---|
| `ja`, `zh`, `ko` | `other` (use noun-specific counters for `ja`/`zh`; batchim particles for `ko`) |
| `en`, `de`, `es`, `it`, `pt` | `one`, `other` |
| `fr` | `one`, `many`, `other` |
| `ru`, `pl` | `one`, `few`, `many`, `other` |
| `ar` | `zero`, `one`, `two`, `few`, `many`, `other` |
