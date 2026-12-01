# Changelog

## [0.9.1] - 2026-12-01

- `verify.mjs --fix` writes the mechanical fixes (contrast, touch targets, focus rings, reduced motion) into the page by itself. Every other fail prints as one line with its fix.
- Taste probes (`scripts/probe-taste.mjs`), run inside verify as advice lines: choice marks in cards and chips, phone nav that wraps, a button out of line with its field, a save bar or toast that shows at the wrong time, controls that change size when selected, native selects beside custom controls, and a width sweep down to 320 px.
- `assets/starter.css`: a craft starter that every page pastes first (44 px targets, focus rings, `[hidden]` that stays hidden).
- `references/systems/`: 12 design systems to pick a direction from.
- `scripts/score-card.mjs`: the score and the final reply come from the verify and review output, not from the model's own number.
- New rules for selection in cards and chips, phone nav, colour that stays in the brand family, styled selects, save bars and toasts, and buttons beside labelled fields.
- Proof: on 11 briefs that were not used for tuning, 3 blind model judges ranked 7 setups per brief. v0.9.1 had the best mean rank (1.64) and placed first on 8 of 11. The judges scored with a rubric calibrated on the author's own blind votes.

## [0.3.1] - 2026-11-23

First public release of `slop-diet`.

- UI and UX design laws with real numbers for spacing, type, contrast, touch targets and motion, routed from one `SKILL.md`.
- A design direction picked from the product's domain, and a list of common AI tells to avoid.
- Motion with purpose: scroll motion that never hides content, with a small starter kit.
- `scripts/verify.mjs`: one command that checks the finished page in a real browser (contrast in every state, focus rings, touch targets, overflow at 320, 390 and 1440 px, heading structure, content visible without JavaScript). Exit 0 pass, 1 floor fail, 2 check error.
- Installs on its own as a Claude Code plugin (`slop-diet@mfsass-skills`) or with `npx skills add mfsass/skills --skill slop-diet`.
