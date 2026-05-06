# Project retrospective template

A two-file template a coding agent (Claude Code, Cursor, etc.) can fill to produce a styled HTML retrospective for any project. Originally built for the Nordén OneFlow prototype — see [examples/retro-norden-act-one.html](examples/retro-norden-act-one.html) and [examples/retro-norden-act-two.html](examples/retro-norden-act-two.html) as reference outputs.

Repo: https://github.com/joaofvalente/jv-ai-retro-template

## Files

| File | What it is |
|---|---|
| `RETRO_TEMPLATE.html` | Annotated HTML skeleton. Self-contained CSS + JS, four CSS variables to brand it, `{{PLACEHOLDERS}}` and `<!-- AGENT: ... -->` comments throughout. |
| `RETRO_PROMPT.md` | The prompt you paste to your coding agent. Tells it what to read, what to compute vs. ask about, tone rules, and how to handle each section. |

## How to use it

1. **Drop both files into the target project**, e.g. `your-project/.docs/retrospectives/template/`.
2. **Edit the four `:root` brand variables** at the top of `RETRO_TEMPLATE.html`:
   ```css
   --brand:    #0055FF;   /* primary accent */
   --positive: #2D8A56;   /* "worked well" */
   --negative: #C44B3F;   /* "needs attention" */
   --bg:       #FAFAF8;   /* page background */
   ```
3. **Paste `RETRO_PROMPT.md` to your coding agent.** Attach `RETRO_TEMPLATE.html` as context (or just say "read the template in this directory"). Tell it the retro window — start date, end date.
4. **Answer when it asks for hours invested**, and any other subjective inputs the prompt flags.
5. The agent writes a new file at `.docs/retrospectives/retro-YYYY-MM-DD.html`. Open it in a browser.

## What good output looks like

Reference outputs in [`examples/`](examples/):
- [retro-norden-act-one.html](examples/retro-norden-act-one.html) — first act, ~93 pages built, 4 days
- [retro-norden-act-two.html](examples/retro-norden-act-two.html) — second act, agent layer + portals + admin

Both share the same skeleton this template ships. The visual identity is cohesive but the content is project-specific.

## Caveat: this template assumes a build-style project

The structure was designed for projects with:
- A definable retro window (a sprint, a phase, a quarter — not "ongoing forever")
- Discrete phases or themes inside that window
- Code metrics worth counting (LOC, files, commits)
- A human/AI collaboration story worth telling
- Both wins and gaps worth naming

Several sections are marked `OPTIONAL` for projects that don't fit that mold — research, ops, docs-only, mostly-ad-hoc work. Drop them rather than pad them. A 6-section retro that's all true beats a 12-section retro padded with filler.

If your project doesn't have phases, drop the Timeline + Phase Sections + Journey Curve. If it isn't an AI collab, drop the Roles row + Collaboration Model. The remaining Header / Overview / Findings / Honest Assessment / Learnings / Footer is enough on its own.

## What this template doesn't do

- **No screenshots.** The template doesn't include any image surface. If you want screenshots in your retro, add them yourself or extend the prompt.
- **No theme switcher.** Light only. The dark Collaboration Model section is intentional, not a dark mode.
- **No print stylesheet.** Looks fine in browser print preview but not optimized.
- **No automation.** This is an agent prompt, not a CLI. There's no `npx generate-retro` — you pipe it through the agent of your choice.

## Sharing it

Easiest path: copy both files into your team's docs repo / wiki / Drive. The HTML is self-contained (one Google Fonts import, no other dependencies). Anyone can fork the four brand variables and they're done.

If you improve the template (better prompt, cleaner structure, new section), open a PR at https://github.com/joaofvalente/jv-ai-retro-template.
