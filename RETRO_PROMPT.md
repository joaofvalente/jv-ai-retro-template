# Retro generation prompt

You are generating a project retrospective using the HTML skeleton in `RETRO_TEMPLATE.html` (in this same directory). Read the template first — it is the source of structure and styling. Your job is to fill it with truthful content drawn from this project's actual history, then write the result to a new file.

## What you produce

A single self-contained HTML file at `.docs/retrospectives/retro-YYYY-MM-DD.html` (use the end date of the retro window, in ISO format). Create the directory if it doesn't exist. **Do not modify the template.**

The output must:
- Be a complete, valid HTML document opening in any modern browser with no external assets except the Google Fonts import already in the template.
- Contain no `{{PLACEHOLDER}}` tokens.
- Contain no `<!-- AGENT: ... -->` comments (delete them all after acting on them).
- Contain no JavaScript or CSS errors.

## What to read before writing

Pull from the project's actual history, in priority order. Skip sources that don't exist — don't invent content to fill them.

1. **Git log over the retro window.** Ask the user for the start date if it's unclear; default end date is today.
   ```
   git log --since="YYYY-MM-DD" --until="YYYY-MM-DD" --pretty=format:"%h %ad %s" --date=short
   git log --since="YYYY-MM-DD" --shortstat --pretty=format:"%h %ad %s" --date=short
   ```
2. **Context files** if present in the project: `.context/overview.md`, `.context/status.md`, `.context/progress.md`, `.context/decisions.md`, `.context/failed-approaches.md`, `CLAUDE.md`, `AGENTS.md`.
3. **Top-level docs**: `README.md`, `package.json` (or equivalent for your stack — `Cargo.toml`, `pyproject.toml`, `go.mod`).
4. **Recent merged PRs** (if `gh` is installed): `gh pr list --state merged --limit 30 --json number,title,mergedAt,additions,deletions`.
5. **Your own session memory** if you were the agent that did the build — moments where the user pushed back, where you got stuck, where something clicked.

## What to compute vs. what's subjective

| Section | How to fill it |
|---|---|
| Cumulative stats (left overview column) | Compute. Pages = route file count; LOC = `find . -name '*.{ts,tsx,js,...}' \| xargs wc -l`; commits = `git rev-list --count HEAD`; source files = directory tree count. |
| Delta stats (right overview column) | Compute over the retro window. New pages = `git diff --diff-filter=A` for route files; new LOC = `git log --shortstat` summed; new commits = `git rev-list --count <since>..HEAD`. |
| Hours invested | **Ask the user.** You can't infer this from git. |
| Tokens / API spend | **Ask the user**, or omit the stat. |
| Retro window dates | Derive from `git log` first/last commit in window; confirm with user. |
| Phase boundaries | Read `.context/progress.md` if it exists; otherwise cluster commits by date + theme and propose phase splits, then confirm with the user. |
| Sentiment of moments (peak / climb / valley / steady) | Subjective. Use commit messages, decision logs, failed-approaches entries, and your own session memory. Don't make every moment a peak. Valleys are part of an honest retro. |
| Findings + learnings + honest assessment | Synthesize from everything above. These are the parts a human will read most carefully. Make them specific, evidence-grounded, and willing to name gaps. |

## Tone rules

- **First-person, plural or singular** — match the project's voice. If `.context/` files use "we", use "we".
- **Evidence-grounded.** Every claim worth making cites something concrete: a file, a PR, a decision, a number, a quote. Vague praise ("we worked well together") doesn't belong.
- **Acknowledge gaps.** The Honest Assessment section exists because retros that only celebrate are useless. If something didn't work, say so. If something is still missing, say so. Don't soften.
- **No marketing voice.** No "transformative", no "revolutionary", no "synergy". Read the existing Nordén retros (linked in the README) for tone calibration if you have access.
- **Tufte signal/noise.** Drop sections that don't apply. Drop stats you can't compute honestly. A 6-section retro that's all true beats a 12-section retro padded with filler.

## Section-by-section rules

The template has `<!-- AGENT: ... -->` comments at the top of every section explaining what that section needs and how to handle repeating blocks. Read each comment before filling the section below it. Specifically:

- **Header (3 paragraphs).** Para 1: where things stood at the start of this window. Para 2: what happened during the window. Para 3: what's ahead. Use `<strong>` once per paragraph max, on the line you most want remembered.
- **Overview hero stats.** Two columns: cumulative (left) vs delta (right). Right column uses `style="color: var(--accent);"` on the hero number and stat values to visually distinguish "new this window".
- **Roles row.** OPTIONAL. Drop entirely if this wasn't a human/AI collab. Otherwise, 4–9 short pills per side describing real, specific contributions (not "wrote code").
- **Timeline.** OPTIONAL. Drop if no distinct phases. If kept, update the two CSS rules at the top of `.tl-track::before`/`::after` so the solid line covers exactly the done items and the dashed line covers exactly the future items. Math: `width_px = item_count × 124`.
- **Journey curve SVG.** OPTIONAL. The single hardest section to do well. Drop if you can't plot it honestly. If kept: 5–12 inflection points across the window, x-coordinates spread evenly across width=1800, y-coordinates from 0 (top, high confidence) to 240 (bottom, low). Draw ONE continuous cubic-bezier path through them. Color rules in the AGENT comment.
- **Phase sections.** OPTIONAL. Drop if no phases ≥3 days. If kept, 3–6 `.moment-card` children per phase. Use the four sentiment classes (`peak`, `climb`, `valley`, `steady`) honestly — don't make every card a peak.
- **Key findings.** 4–9 cards. Tag classes: `.positive` ("Worked well"), `.negative` ("Needs attention"), `.neutral` ("Insight" or "Open question"). Each card needs evidence + a "So what" line.
- **Honest assessment.** OPTIONAL but strongly recommended. Two columns: headline summary on the left, what's still missing / hard / ahead on the right. Don't soften.
- **Collaboration model.** OPTIONAL. Dark section with 3–6 cells describing the workflow that emerged. Last cell needs `class="collab-cell collab-cell--last"`. Update the `repeat(N, 1fr)` to match your N.
- **Learnings.** 5–9 numbered cards. Different from findings: a finding is "what this project showed"; a learning is "what we'll carry forward, anywhere". Title in 5–8 words; body 2–4 sentences.
- **Footer.** One short paragraph on how the retro itself was produced (tools, time spent).

## Brand tokens

Before generating, confirm with the user that the four `:root` variables at the top of `RETRO_TEMPLATE.html` (`--brand`, `--positive`, `--negative`, `--bg`) are set to their team's brand colors. If they haven't customized them, the output will inherit Nordic Blue + greens / reds / Scandinavian-light cream — fine for a draft, worth swapping for a real share.

## Failure modes to avoid

- **Filling sections you should drop.** If the project has no distinct phases, drop the Timeline and Phase Sections — don't pad them.
- **Inventing metrics.** If a stat isn't in the data, omit the `.oh-stat` block. Never guess "~5,000 lines" or "~10 hours".
- **Leaving placeholder tokens or AGENT comments in the output.** Final HTML must be clean.
- **Forgetting to recompute the timeline track widths.** If you change the number of `.tl-item`s, you must update `.tl-track::before` width and `.tl-track::after` left + width in the CSS.
- **Generic "AI tone".** Purple gradients, em-dashes everywhere, "we explored... we discovered... we reflected". Match the project's actual voice. If it has none yet, write plainly.
- **Skipping the user's hours estimate.** Ask before generating, even if it makes the prompt longer. Hours are the one stat that gives shape to "how much work this was".

## When you're done

Open the file in your head: does any section read as filler? Does the Honest Assessment actually name things that didn't work? Does the curve plot a story or a flat line? Iterate once before declaring it done.
