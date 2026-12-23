# OncoLens knowledge

The knowledge base of the OncoLens research: what is known about training small models to extract information from oncology patient records. It is a *cortex*: agents read sources, keep the claims worth keeping, and fuse them into pages.

- Start reading at [`cortex/index.md`](cortex/index.md).
- What it is for, and what belongs in it: [`cortex/profile.md`](cortex/profile.md).

In Claude Code, opened in this folder:

| Command | What it does |
|---|---|
| `/cortex add <file or URL>` | Reads one source into the cortex |
| `/cortex ask <question>` | Answers from what the cortex holds |
| `/cortex investigate <question>` | Looks for sources that answer an open question |
| `/cortex verify` | Checks draft claims against their sources |
| `/cortex consolidate` | Fuses the collected claims into better pages |

The skills come from [avreymi-asraf/skills](https://github.com/avreymi-asraf/skills). To update them: `npx skills update`.
