# Localization readiness checks for game projects

Two read-only skills for coding agents, written from the point of view of a Japanese translator. Together they tell a team what to fix or add **before** text goes to a translator or to an AI translation pipeline.

| Skill | Looks at | Owned by | Typical findings |
|---|---|---|---|
| **`skills/i18n-precheck/`** | code and engine settings | engineers | string concatenation, unnamed `%s`, C# `$"..."`, hand-rolled plurals, hardcoded UI text, no locale font, word wrap that needs spaces, encoding |
| **`skills/lockit-check/`** | the lockit: string tables, dialogue data, glossary, character sheet, world and scenario docs, variables sheet | writers, narrative and loc leads | no speaker or listener on dialogue, shared lines with mixed speakers, no `max_length`, no character voice sheet, placeholders without examples, tables sorted by key |

They are split because the owners, the method, and the fix differ. Code findings are grep hits with a refactor as the fix. Lockit findings are judgments about completeness with authoring as the fix. Run both; each report points to the other.

Both run inside a coding agent (Claude Code, Codex CLI, Cursor, or any agent that loads `SKILL.md`). They read local files and write one Markdown report each. They do not modify the project and do not send anything anywhere by themselves.

## Install

1. Clone or download this repository.

   ```sh
   git clone https://github.com/RyutaYazawa/loc-check-skills.git
   ```

2. Copy the two folders under `skills/` to where your agent loads skills:
   - Claude Code: `.claude/skills/i18n-precheck/` and `.claude/skills/lockit-check/` in the project, or under `~/.claude/skills/` for all projects.
   - Codex CLI: `.agents/skills/<name>/` in the project.
   - Other agents: any folder they scan for `SKILL.md`, or paste `SKILL.md` plus `references/checks.md` into the conversation.
3. Open the project in the agent and ask:

   > Run the i18n precheck on this project and write the report to `i18n-precheck-report.md`.

   > Run the lockit check on this project and write the report to `lockit-check-report.md`.

## Privacy

The skills make no network calls. Whether the agent that runs them is local or cloud-hosted is a property of the agent. If the project contains unreleased story text, check the agent's data policy first and prefer a local agent. Each report states at the top whether the agent was local or cloud-hosted.

## Without an agent: three grep commands

These catch the three most common code blockers. They need [ripgrep](https://github.com/BurntSushi/ripgrep) (`rg`); replace with `grep -rnE` if you do not have it. The trailing `.` matters when the command is run by a script (without it, `rg` waits on stdin).

```sh
# 1. String concatenation with a variable (word order cannot be changed by the translator)
rg -n '"[^"]*"\s*\+\s*[A-Za-z_]' -g '*.{cs,cpp,h,gd,ts,js}' . | rg -v 'Debug\.Log|UE_LOG|print\(|\+ "/"'

# 2. C# string interpolation (evaluated at compile time; cannot be localized)
rg -n '\$"[^"]*\{[^}]+\}' -g '*.cs' .

# 3. printf-style %s / %d without a position index (cannot be reordered)
rg -n '%[sd]' -g '*.{cs,cpp,h,gd,py,lua,js,ts}' . | rg -v '%[0-9]+\$'
```

Ignore hits in logging, paths, key building, shader code, and tests. Everything the player can read counts.

For the lockit there is no grep. Open the string table and count the columns: if `speaker` and `listener` are not there, that is the first thing to add.

## What to do with the results

1. Fix the code Blockers (usually few and mechanical).
2. Add `speaker`, `listener`, `scene` columns to the string table, for new lines first.
3. Write a one-page character voice sheet for the three characters with the most lines.
4. List the ten most frequent placeholders with example values and, for countable items, the counter word.

Those four steps remove most of the guessing a translator, human or machine, would otherwise do.

## Tested on

See `examples/` for the raw output of the grep checks against two public projects: Unity Open Project 1 (Unity, C#, Unity Localization) and The Battle for Wesnoth (C++, gettext, WML dialogue). They show what real hits and real false positives look like.

## Layout

```
.
├── README.md
├── i18n-precheck/
│   ├── SKILL.md
│   ├── references/checks.md      # 7 code checks + what needs a person
│   ├── references/engines.md     # Unity / Unreal / Godot / web
│   └── assets/report-template.md
├── lockit-check/
│   ├── SKILL.md
│   ├── references/checks.md      # 6 lockit checks
│   ├── references/formats.md     # CSV, PO, Unity tables, Yarn, Ink, Ren'Py, WML
│   └── assets/report-template.md
└── examples/
    ├── unity-open-project-1.md
    └── wesnoth.md
```

## License

MIT. Use it, fork it, translate it.
