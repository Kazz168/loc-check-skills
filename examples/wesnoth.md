# Example run: The Battle for Wesnoth

Repository: https://github.com/wesnoth/wesnoth (C++, gettext, WML scenario data). Checked 2026-09-16 on a sparse checkout of `src/gui`, `src/game_initialization`, `data/campaigns/Heir_To_The_Throne`, `data/core/units`, `po/wesnoth-httt`.
Read-only. Nothing was uploaded. Wesnoth has been localized into dozens of languages for twenty years, so this run mostly shows what a mature lockit looks like, plus the residue that even a mature project carries.

## i18n-precheck

| Check | Raw hits | Player-facing | Example |
|---|---|---|---|
| 1 concatenation | 290 | some | `src/savegame.cpp:167` `gui2::show_error_message(_("The file you have tried to load is corrupt") + "\n\n" + e.what());` and `src/savegame.cpp:66` `label + "-" + _("Auto-Save")` |
| 2 unnamed format | – | 0 found in the sample | placeholders use gettext with **named** `$name` variables: `VGETTEXT("A game ($name|, $scenario|) has been created", {{"name", name}, {"scenario", scenario}})` |
| 3 plurals | – | ok | `VNGETTEXT(...)` (ngettext) is used for count-dependent sentences, so CLDR plural forms apply |

**Triage notes.** Most of the 290 hits are log macros, path building, and WML markup (`"~RC(" + ... + ")"`). The player-facing residue is the pattern `translated sentence + separator + untranslated system string`, which is acceptable for error dialogs and awkward for save labels (`Auto-Save` after a hyphen is fine in English and reads oddly in Japanese, where the label would normally come first).

## lockit-check

| Check | Finding | Severity |
|---|---|---|
| 1 speaker | WML dialogue carries `speaker=` on every `[message]`; the PO gatherer exports it as a `#.` comment (`#. [message]: speaker=Delfador`) with the file and line, so the translator sees the speaker on every line | ok |
| 1 listener | not modeled; implicit from the scenario | Medium |
| 1 notes | writers add `#po:` comments in WML next to hard lines (`#po: the "dream" Konrad refers to is the intro storytext...`), which reach the translator as `#.` comments | ok, and a good pattern to copy |
| 2 shared lines / gender | unit names have female variants via the `female^` prefix (`name= _ "female^Dune Skirmisher"`, 63 unit files), which is the same problem as a guard line spoken by both genders, solved at the data level | ok |
| 6 ordering | PO entries follow file order, and file order follows scenario order, so conversations stay together | ok |

Translation state of the sampled campaign (`po/wesnoth-httt/ja.po`): 1,233 entries, 585 with an empty `msgstr` (untranslated). That is a coverage fact, not a lockit defect, but it is what a Japanese player would meet.

## What this run shows about the checks

- A gettext pipeline with named variables and `ngettext` passes checks 2 and 3 by construction. The remaining code residue is the `+ "\n\n" +` style, which the check finds and a reader triages in minutes.
- The `#po:` comment convention and the `female^` prefix are two cheap, proven answers to lockit checks 1 and 2. They are worth citing when a team asks "what does adding context even look like".
