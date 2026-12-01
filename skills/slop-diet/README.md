<p align="center"><sub><a href="../../README.md">mfsass/skills</a> / slop-diet</sub></p>

<h1 align="center">slop-diet</h1>

<p align="center"><strong>Make AI-built interfaces look designed, not generated.</strong></p>

<p align="center">
  <a href="../../LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-blue.svg"></a>
  <img alt="Node 22+" src="https://img.shields.io/badge/Node-22%2B-339933.svg">
  <a href="https://skills.sh"><img alt="skills.sh" src="https://img.shields.io/badge/skills.sh-compatible-black.svg"></a>
  <img alt="Claude Code plugin" src="https://img.shields.io/badge/Claude_Code-plugin-D97757.svg">
</p>

<img src="../../docs/images/slop-diet/demo.gif" alt="slop-diet in 30 seconds: an agent builds a page, the skill applies design laws, the page passes its checks" width="100%">

**slop-diet** is for people who build UIs with Claude Code, Cursor or Codex and keep getting the same generic, AI-looking page. It gives the agent clear design rules, then checks the finished page.

## Install

**Claude Code**

```text
/plugin marketplace add mfsass/skills
/plugin install slop-diet@mfsass-skills
```

**Codex, Cursor and other agents** (with the [Skills CLI](https://skills.sh))

```bash
npx skills add mfsass/skills --skill slop-diet -a codex
npx skills add mfsass/skills --skill slop-diet -a cursor
```

This copies the skill to `.agents/skills/slop-diet`, where Codex and Cursor read it. Add `-g` to install for all projects. Use `-a claude-code` to install without the plugin (`.claude/skills`).

<details>
<summary><strong>Manual copy</strong></summary>

Copy this folder (`skills/slop-diet/`) into `.agents/skills/` (Codex, Cursor) or `.claude/skills/` (Claude Code). It carries its own `LICENSE` and `THIRD_PARTY_NOTICES.md`.

</details>

> [!TIP]
> After installing, try: `Build a pricing page for my invoicing app`

## What it does

- **Your pages pass the basics.** Contrast and touch-target checks run in a real browser, and the agent fixes what fails.
- **Real design rules.** Spacing, type and colour follow concrete numbers, with a look that fits your product.
- **No AI tells.** Hype copy, pulsing dots and neon gradients stay out.
- **Motion with a purpose.** Animation never hides content.
- **Your brief wins.** If you ask for something a rule bans, the skill follows you.

## Before and after

![A typical AI-style coffee landing page and budgeting dashboard, and the same pages refined with slop-diet](../../docs/images/slop-diet/before-after.png)

<sub>Before: a typical AI-style page, generated to show the usual tells. After: Claude Opus refining that exact page with slop-diet. Best of two identical runs per page, no hand edits.</sub>

## How it compares

We put slop-diet head to head with the leading front-end skills: [Impeccable](https://github.com/pbakaus/impeccable), [taste-skill](https://github.com/Leonxlnx/taste-skill) and Anthropic's [`frontend-design`](https://github.com/anthropics/skills). In our tests it followed the UI and UX laws most consistently.

### By the numbers (v0.9.1)

Blind judges ranked the pages without knowing which skill built them. All builds on Claude Sonnet.

| Setup | Mean rank on 11 briefs (1 = best) | First place |
|---|---|---|
| slop-diet v0.9.1 | **1.64** | 8 of 11 |
| Impeccable | 4.73 | 0 |
| `frontend-design` | 4.91 | 1 |
| taste-skill | 5.09 | 0 |
| No skill | 5.73 | 0 |

<sub>Two earlier slop-diet versions were also in the round (mean rank 2.91 and 3.00), so the ranks run from 1 to 7.</sub>

<details>
<summary>How we measured</summary>

Eleven briefs (landing pages, a CRM record, data tables, stay and flight search, settings, page fixes, and a bait brief that asks for neon gradients and emoji), one sealed headless build per brief and setup. Judges rendered each page in a real browser at 1440 and 390 px, measured contrast, font size and sideways scroll with a script, and ranked the pages with a fixed rubric. The rubric is our own and the data is private, so read this as a signal, not a ranking.

</details>

### Same task on Haiku, Sonnet and Opus

![slop-diet building the same beach music festival site on Claude Haiku, Sonnet and Opus, at desktop and phone width](../../docs/images/slop-diet/models-side-by-side.png)

<sub>One brief: a site for a fictional beach music festival with a line-up by day, a timetable filter, a ticket picker with a running total, travel info and an FAQ. One build per model, no hand edits. Each column shows cost and build time. These three pages were not judged. In a separate blind test on another brief, slop-diet on Sonnet ranked first, Impeccable on Sonnet second, slop-diet on Opus third and slop-diet on Haiku fourth.</sub>

## Credits

Licenses and what was adapted are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) in this folder.

- [Impeccable](https://github.com/pbakaus/impeccable) by Paul Bakaus (Apache-2.0). Mode names, colour vocabulary, craft-floor idea.
- Adham Dannaway.
- [Anthropic `frontend-design`](https://github.com/anthropics/skills). Clusters of default AI choices.
- [jakubkrehel/skills](https://github.com/jakubkrehel/skills) (MIT). Motion timings and easing values.
- [Emil Kowalski's design engineering work](https://github.com/emilkowalski/skills) (MIT). Motion ideas.
- [Laws of UX](https://lawsofux.com), [WCAG 2.2](https://www.w3.org/TR/WCAG22/), [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/). Checklist numbers.
