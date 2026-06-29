# planboard

**An agent skill for interactive planning.**

When you ask a coding agent to plan a feature, weigh approaches, or compare options, it usually answers with a wall of prose. That's hard to skim, hard to respond to surgically, and easy to half-read. planboard replaces the wall of text with an **interactive HTML artifact** — rendered in *your project's own design system* — that lays the options out as visual cards, turns each open question into a clickable control, and lets you annotate any specific part inline. You make your choices, export them, and the agent continues from your real decisions.

Clarifying requirements up front means far less interference once implementation starts.

## What you get

- **Visual option cards** — each decision shows its alternatives side by side with summary, pros/cons, and effort/risk tags.
- **Click to decide** — pick one option per decision instead of describing it in a reply.
- **Inline annotations** — leave a free-text comment on any card.
- **One-click round-trip** — *Export feedback* serializes your `{decisions, comments}` to JSON, copies it to your clipboard, and shows it in a textarea.
- **Themed to your app** — the agent detects your Tailwind config / CSS variables / component styles and maps them onto the template so the artifact looks like the real product, not a generic page.
- **Zero dependencies** — the template is a single self-contained HTML file (inline CSS + vanilla JS). No build step, no network calls.

## How the round-trip works

1. You ask the agent to plan / compare options / discuss an approach.
2. The agent detects your design system, copies `template/planboard.html` into your repo (e.g. `.planboard/plan.html`), and fills it with the real options.
3. It opens the file in your browser (`open` on macOS, `xdg-open` on Linux).
4. You select an option per decision, comment on anything, and click **Export feedback**.
5. You paste the JSON back to the agent (or save it to `.planboard/feedback.json`).
6. The agent ingests your decisions and proceeds to implementation.

The exported JSON looks like:

```json
{
  "decisions": { "storage": "storage-sql", "rollout": "rollout-flag" },
  "comments": { "storage-kv": "no appetite for a new datastore right now" }
}
```

## Install

planboard is a standard agent skill — a directory containing `SKILL.md`. Install it whichever way your agent loads skills:

- **Drop-in:** copy this folder into your agent's skills directory, e.g.
  ```bash
  cp -r planboard ~/.claude/skills/planboard
  ```
  (or your project's `.claude/skills/`, or wherever your agent discovers skills).
- **Skills CLI:** if your agent ships a skills CLI, point it at this directory to register it.

Only the skill's one-line `description` is loaded into the agent's context up front. The full instructions and the HTML template load **only when the skill is actually used** — progressive disclosure, so it costs nothing until you need it.

Once installed, just ask: *"plan this out and let me pick"* / *"compare the options for X"* / *"let's discuss the approach first."*

## Try the template directly

```bash
open template/planboard.html        # macOS
xdg-open template/planboard.html    # Linux
```

It ships with placeholder data so you can see the interaction and the export round-trip immediately.

## Theming

Open `template/planboard.html` and edit the CSS variables at the top of the `<style>` block (`--pb-bg`, `--pb-fg`, `--pb-primary`, `--pb-border`, `--pb-radius`, `--pb-font`, …). The agent does this automatically from your detected design tokens, but you can also tweak them by hand.

## Status

**Functional v0.** The skill, the template, and the export round-trip all work today. The data model (`decisions` / `options` / `comments`) is intentionally small and may grow (e.g. multi-select decisions, dependencies between decisions, richer annotation anchoring). Feedback welcome.

## License

MIT © 2026 David Chung. See [LICENSE](LICENSE).
