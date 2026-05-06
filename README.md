# AI Retro Template

A retrospective template your coding agent fills in for you. You give it a date range and your project; it gives you back a self-contained HTML retro that looks polished and reads honestly.

> Repo: https://github.com/joaofvalente/jv-ai-retro-template

## See it before you read about it

Two real outputs from the [Nordén OneFlow prototype](https://github.com/joaofvalente/norden-experience):

- [examples/retro-norden-act-one.html](examples/retro-norden-act-one.html) — first 4 days, 93 pages built
- [examples/retro-norden-act-two.html](examples/retro-norden-act-two.html) — agent layer, dealer portal, admin backoffice

Open either file in a browser to see what your retro can look like.

## Quick start

**1. Drop the template into your project**

```bash
git clone https://github.com/joaofvalente/jv-ai-retro-template.git
mkdir -p your-project/.docs/retrospectives/template
cp jv-ai-retro-template/{RETRO_TEMPLATE.html,RETRO_PROMPT.md} \
   your-project/.docs/retrospectives/template/
```

**2. Set your brand colors** *(once per team)*

Open `RETRO_TEMPLATE.html` and edit the four variables at the top of `:root`:

```css
--brand:    #0055FF;   /* primary accent */
--positive: #2D8A56;   /* "worked well" */
--negative: #C44B3F;   /* "needs attention" */
--bg:       #FAFAF8;   /* page background */
```

Everything else cascades from those four.

**3. Tell your coding agent to use it**

Open Claude Code, Cursor, or any agent in your project and say:

> Read `RETRO_PROMPT.md` and `RETRO_TEMPLATE.html` in `.docs/retrospectives/template/`. Generate a retro for the last two weeks.

The agent will read your git history, project docs, and any `.context/` files, ask you for hours invested, and write the result to `.docs/retrospectives/retro-YYYY-MM-DD.html`.

That's it. Open the file in a browser.

## Get the best results: pair it with a project context scaffold

This template works on any project, but it works **dramatically better** when your project already has a structured context layer the agent can read from.

If you don't already have one, install [jv-project-context-scaffold](https://github.com/joaofvalente/jv-project-context-scaffold) first. It sets up a small `.context/` folder where your agent automatically logs:

- Project overview, current status, blockers
- Decisions and their rationale
- Things that didn't work (and why)
- Progress milestones with ISO dates

When the retro generator runs, it reads those files for free. No git archaeology, no "what were we doing again?" — the source material for an honest retro is already there.

Without the scaffold, the agent leans on `git log` alone, and you'll spend more time answering its questions.

## What's in this repo

| File | What it does |
|---|---|
| `RETRO_TEMPLATE.html` | The HTML skeleton. Self-contained CSS + JS. Four brand variables, `{{PLACEHOLDERS}}` and `<!-- AGENT: ... -->` instructions throughout. |
| `RETRO_PROMPT.md` | The prompt your agent reads. Tells it what data to pull from, what to compute vs ask about, tone rules, and how to handle each section. |
| `examples/` | Two reference outputs from a real project. |

## Is this the right template for your project?

**Good fit** — projects with:
- A definable retro window (a sprint, a phase, a quarter)
- Discrete phases or themes inside that window
- Code metrics worth counting (LOC, files, commits)
- Wins *and* gaps worth naming honestly

**Less good fit** — research projects, ongoing ops work, docs-only repos, mostly-ad-hoc work. Several sections in the template are flagged `OPTIONAL` so the agent drops them when they don't apply, but if most sections would be dropped, you might want a simpler format.

## Contributing

Found a way to make the template better? Better prompt, cleaner structure, a section that earns its keep? Open a PR.

Built by [@joaofvalente](https://github.com/joaofvalente).
