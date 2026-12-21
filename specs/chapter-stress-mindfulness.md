# Spec: Stress & Mindfulness chapter

Status: draft · Track A1 · Slug: `stress-mindfulness`

## Why
The README promises the *mind* pillar (stress management, mindfulness). Nothing covers it yet. This chapter also closes the loop on chapter Zero: it gives the mind pillar a *measurable* biomarker (HRV/RHR), so the measurement framework isn't just a body-pillar tool.

## Scope
In: what stress is physiologically (acute vs. chronic, the stress response), why chronic stress harms body+brain+mind, HRV and resting heart rate as trackable stress indicators, and low-risk interventions (slow breathing, mindfulness/meditation) framed through Zero's measure→compare→progress loop.
Out: clinical anxiety/depression treatment, trauma therapy, medication, supplements. Point readers to professionals for those.

## Outline
1. `#` title with emoji (candidate: 🧘 or 🧠).
2. `##` What stress actually is — acute stress response (sympathetic activation) vs. chronic stress; cortisol; why chronic elevation is the problem.
3. `##` Making it measurable — HRV as the headline stress biomarker, RHR as the accessible proxy; how to read them; explicit callback to chapter Zero's three phases.
4. `##` Interventions worth measuring — slow/diaphragmatic breathing (~6 breaths/min), mindfulness meditation; run each through measure→compare→progress.
5. `##` Tradeoffs & limits — consistency over intensity; when to seek a professional; the "world is a tradeoff" opportunity-cost callback.
6. `## Sources`.

## Claims requiring a source (fill during implementation)
- Chronic stress ↔ cardiovascular / immune / metabolic harm → WHO or major review.
- HRV inversely associated with stress / higher HRV ~ better autonomic balance → peer-reviewed.
- Slow breathing (~0.1 Hz / 6 bpm) raises HRV / vagal tone → peer-reviewed.
- Mindfulness meditation reduces perceived stress → meta-analysis (e.g. MBSR literature).
Each gets a linked entry in `## Sources`. Anything not sourceable is dropped or explicitly labeled a reasonable inference (per constitution).

## Assets
Name `stress-mindfulness-<topic>.<ext>` in `asset/`. Likely: `stress-response.png` (acute vs chronic curve), `stress-hrv.png` (HRV reading from a wearable). Reuse rather than duplicate if an existing asset fits. Placeholders allowed in draft PR; real images before merge.

## Acceptance criteria
- [ ] `stress-mindfulness.md` at root, EN switcher header as first line.
- [ ] Voice matches existing chapters (first-person, playful, e.g. a "🤭"-style aside); no formalization.
- [ ] Every empirical claim cited in `## Sources`; no prescriptive medical advice.
- [ ] Explicit callback to chapter Zero's measure→compare→progress.
- [ ] Added under `# Chapters` in root `README.md` **and** `fa/README.md`.
- [ ] `fa/stress-mindfulness.md` translated (fa switcher header, `../asset/` paths) OR an issue opened tagging the translator.
- [ ] Image lines use `</br>` where a break is wanted; paths correct for file depth.
- [ ] Passes the Track B consistency-check once that exists.
