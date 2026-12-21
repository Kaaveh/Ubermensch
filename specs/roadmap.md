# Roadmap

Three tracks, worked in order within each track. Each item gets its own spec (`specs/<track>-<slug>.md`) before implementation, one PR per item.

## Track A — Content (chapters)
0. **respiratory-home-care** — practical home-care protocol for someone with a contagious respiratory illness (flu, COVID-19, colds/RSV), each step paired with its mechanism; CDC/WHO public guidance. Spec: `chapter-respiratory-home-care.md`. Prioritized ahead of the queue by Kaaveh, 2026-12-21. ← current
1. **stress-mindfulness** — stress biology, HRV/RHR as its biomarkers, mindfulness & breathwork as interventions. Spec: `chapter-stress-mindfulness.md`. ← next
2. **sleep** — sleep architecture, measurable indicators (RHR, HRV, sleep stages from wearables), hygiene protocol. Natural continuation of chapter Zero's example.
3. **blood-biomarkers** — which panels, how often, how to read them; extends chapter Zero directly.
4. **nutrition** — diet ↔ blood attributes; teased at the end of chapter Zero.

## Track B — Tooling
1. **consistency-check** — a script (Python or Node, zero-config) verifying: filename parity across languages, switcher headers present and correct, image paths resolve, README indexes match existing files, asset naming convention. Run locally first.
2. **ci** — run consistency-check as a GitHub Action on PRs.

## Track C — Publishing
1. **site** — publish via GitHub Pages. Constraint: repo stays plain-Markdown-readable on GitHub; no restructuring of content files. Evaluate: Pages from Markdown directly vs. mdBook/MkDocs with i18n support (must handle RTL for `fa/`).

## Languages
Next language: `de/`, but gated on Track B item 1 — don't multiply files before parity is machine-checked.

## Sequencing for now
A0 (respiratory-home-care, prioritized 2026-12-21) → A1 (stress-mindfulness chapter) → B1 (consistency-check) → C1 (site) → reassess.
