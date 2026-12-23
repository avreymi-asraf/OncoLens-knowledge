# OncoLens knowledge

This repository is a cortex: a knowledge base kept by agents, about training small models to extract information from oncology patient records. The `cortex` skill holds the operations and the forms; `cortex/profile.md` says what this cortex is for and what it accepts. Read both before writing anything here.

| Path | Holds |
|---|---|
| `cortex/` | `profile.md`, `index.md` (the map, start here), `claims/`, `pages/`, `questions/` |
| `sources/` | `raw/` originals, `extract/` one file per source: our notes, then its text |
| `.agents/skills/` | The installed skills, linked from `.claude/skills/`. Copies of `avreymi-asraf/skills`, recorded in `skills-lock.json`: change a skill there, not here |

Run from the root of the repository, before every commit; it must pass:

    uv run .agents/skills/cortex/scripts/cortex.py check

**This repository is public.** Nothing about a patient enters it, in any form, including de-identified excerpts of hospital records. Internal matters of the hospital or of the project (people, meetings, budgets, access) do not belong here either. Of a copyrighted text, store the passages the claims rest on, not the whole.

Python runs only through `uv`.
