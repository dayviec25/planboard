---
name: planboard
description: Generate an interactive HTML planning artifact in the project's design system when the user wants to compare options or discuss an approach, instead of a wall of text.
---

# planboard

When the user asks you to **plan**, **compare options**, **weigh tradeoffs**, or **discuss an approach** before implementing, do not reply with a wall of prose. Produce an interactive HTML artifact that renders the options as visual cards, embeds the open decisions as clickable controls, and lets the user annotate any part inline. The user reviews it in the browser, makes their choices, exports them, and you proceed from their actual decisions — clarifying requirements up front means far less interference mid-implementation.

> Progressive disclosure: only this skill's `description` is loaded into context up front. These full instructions and the template load only when the skill is actually invoked, so they cost nothing until you need them.

Follow these steps in order.

## 1. Detect the project's design system

Make the artifact look like the real app, not a generic page. Scan the repo for design tokens and reuse them:

- **Tailwind** — `tailwind.config.{js,ts,cjs,mjs}`, `theme.extend.colors`, fonts, radii, spacing.
- **CSS variables** — `:root { --... }` blocks in global CSS (`globals.css`, `app.css`, `index.css`, `styles/`), often shadcn/ui-style `--background`, `--foreground`, `--primary`, `--radius`.
- **Existing components** — button/card styles, border radius, shadow conventions, font stack.
- **Design config** — `theme.json`, design-tokens files, CSS-in-JS theme objects.

Map what you find onto the CSS variables at the top of the template (`--pb-bg`, `--pb-fg`, `--pb-primary`, `--pb-border`, `--pb-radius`, `--pb-font`, etc.). If you find nothing, keep the neutral defaults.

## 2. Populate the template

Copy `template/planboard.html` to a working path in the repo (e.g. `.planboard/plan.html`; create the `.planboard/` directory if needed). Then:

- Replace the placeholder `PLANBOARD_DATA` array with the real plan. Each **decision** is a question the user must resolve; each decision holds 2+ **options** rendered as selectable cards (title, summary, pros, cons, optional effort/risk tags).
- Theme it by editing the CSS variables to the tokens you detected in step 1.
- Keep it fully self-contained — inline CSS and vanilla JS only, no network dependencies.

Write clear, comparable options. Surface the real tradeoffs; do not pad with filler.

## 3. Open it in the browser

- macOS: `open .planboard/plan.html`
- Linux: `xdg-open .planboard/plan.html`

Tell the user to make their selections, add comments on anything that needs annotation, then click **Export feedback**.

## 4. Read the feedback back

The template serializes `{decisions, comments}` to JSON, copies it to the clipboard, and shows it in a textarea. The user can paste it back to you, or save it to `.planboard/feedback.json`. Ingest that JSON:

- `decisions` — the chosen option id per decision.
- `comments` — free-text notes keyed by card/decision id.

Confirm your reading of their choices in one short summary, then proceed to implementation guided by those decisions. If a comment changes the plan materially, regenerate the artifact rather than guessing.
