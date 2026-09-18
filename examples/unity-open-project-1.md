# Example run: Unity Open Project 1 ("Chop Chop")

Repository: https://github.com/UnityTechnologies/open-project-1 (Unity, C#, Unity Localization package). Checked 2026-09-16 on a sparse checkout of `UOP1_Project/Assets/{Scripts,LocalizationFiles,ScriptableObjects,TextData}`.
Read-only. Nothing was uploaded. This is the raw grep evidence with the triage a report would apply, not a full report.

## i18n-precheck

| Check | Raw hits | Player-facing | Example |
|---|---|---|---|
| 1 concatenation | 26 | 1 | `Scripts/UI/Inventory/UIInspectorDescription.cs:18` `_textHealthRestoration.text = "+" + itemToInspect.HealthResorationValue;` |
| 2 C# interpolation | 26 | 0 | all in `Editor/` tooling and exceptions (`StateMachine/Editor/TransitionTableEditor.cs`) |
| 4 hardcoded `.text =` | 5 | 0 | editor window buttons (`Quests/Editor/QuestEditorWindow.cs`), one empty-string reset |
| 5 locale fonts | – | ok | `Scripts/Localization/Editor/LocalizeComponent_TMProFont.cs` localizes the TMP font per locale |

**Triage notes.** The 25 filtered concatenation hits build asset keys (`"L" + lineIndex + "-" + _name`) and asset paths; they never reach the player. The one real hit shows a number rendered with a hardcoded `+` sign: in Japanese the same information would normally read `回復 +12` or `+12` depending on the UI, so the sign and the number should go through the string table as a formatted string, not be concatenated.

**Localization API in use.** `LocalizedString` on `ItemSO` (name, description), `DialogueDataSO` (lines and choices), `ActorSO` (actor name). Smart Format arguments are used (`_textName.StringReference.Arguments = new[] { new { Purpose = 0, Amount = 1 } }`), which is the named-placeholder path the check recommends.

## lockit-check

| Check | Finding | Severity |
|---|---|---|
| 1 speaker / listener | Speaker exists: each dialogue line's `LocalizedString` entry carries the actor in a `Comment` metadata, parsed back by `DialogueDataSO.SetActor`. **Listener does not exist** in the data model. | High for listener |
| 3 length limits | no `max_length` metadata on UI strings | Medium |
| 4 reference docs | `Docs/` holds readme and wiki images only; no character sheet or glossary in the repo (the project wiki may hold them) | High if dialogue ships without one |
| 6 ordering | keys encode dialogue and line order (`D{n}-{name}`, `L{n}-{name}`, `C{n}-{name}`), so scene order survives export | ok |

Locales present: `en`, `fr`, `it`. No `ja` locale and no CJK font asset in the sparse checkout, which is expected for a project that never targeted Japanese; it means the font check would be the first thing to do if it did.

## What this run shows about the checks

- The raw-hit to real-hit ratio (26 : 1) is normal for a Unity project that builds keys by concatenation. The filter in check 1 and a quick read of the file path handle it.
- A project can pass most code checks and still fail the lockit on `listener`: the data model has the speaker because the dialogue UI needs it, and has no listener because nothing in the game needs it. Only the translator needs it.
