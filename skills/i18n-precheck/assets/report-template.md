# i18n Pre-check Report

Project: `<repo or folder name>`
Engine: `<Unity 2022 / Unreal 5.4 / Godot 4 / web / other>`
Direction: `<source>` -> `<targets>` (Active traits: `<e.g. text-expansion, plural-gender, no-space-cjk>`)
Scanned: `<date>` · `<N>` source files · Skipped: `<dirs / packages>`
Localization API in use: `<Unity Localization / FText / tr() / gettext / none>`
Raw grep hits: `<n>`, of which `<m>` player-facing (the rest: logging, key building, editor code)
Agent: `<local | cloud-hosted>` (project files were read, nothing was uploaded by this skill)

## Summary

| Severity | Count |
|---|---|
| Blocker | 0 |
| High | 0 |
| Medium | 0 |
| Info | 0 |

**Read these three first**

1. `<path:line>` — `<one line>`
2. `<path:line>` — `<one line>`
3. `<path:line>` — `<one line>`

## Findings

### 1. String concatenation with variables — Blocker

| Location | Snippet | Why it matters | Smallest fix |
|---|---|---|---|
| `path:line` | `"..." + var` | word order differs across languages; fragments cannot be reordered | one named-placeholder string in the table |

### 2. Unnamed positional format arguments — Blocker / Info

...

### 3. Plurals, gender, counters, and particles

...

### 4. Hardcoded user-facing strings — High

...

### 5. Locale fonts & glyph coverage — Medium

...

### 6. Line breaking & source layout assumptions — Medium

...

### 7. Encoding — Info / Medium

...

## Not checked (needs a person)

- String tables, dialogue data, and reference docs: run `lockit-check`

- Text baked into textures or video
- Fixed-width UI elements (expansion or wide-glyph clipping)
- Voice lines and lip-sync constraints
- Date / number / currency formatting per locale
- Locale-aware sorting (collation)
- Input fields (IME composition for CJK, or BiDi/RTL input if applicable)

## Rerun without this skill

```
rg -n '"[^"]*"\s*\+\s*[A-Za-z_]' -g '*.{cs,cpp,h,gd,ts,js}' .      # concatenation
rg -n '\$"[^"]*\{[^}]+\}' -g '*.cs' .                               # C# interpolation
rg -n '%[sd]' -g '*.{cs,cpp,h,gd,py,lua,js,ts}' . | rg -v '%[0-9]+\$' # unnamed %s / %d
```
