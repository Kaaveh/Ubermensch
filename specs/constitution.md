# Constitution

Non-negotiable rules for every contribution. Unit specs may add to these, never override them.

## Structure
- English at repo root is canonical. Translations live in flat `<lang>/` dirs mirroring root exactly (today: `fa/`; planned: `de/`, `fr/`, `ko/`, `ja/`).
- One chapter = one `<slug>.md` at root, lowercase-kebab-case English slug in every language.
- `asset/` is shared by all languages, never duplicated. Images named `<chapter-slug>-<topic>.<ext>`.
- Root `README.md` `# Chapters` section is the canonical index; each `<lang>/README.md` mirrors it. No index entry may point at a missing file.

## Formatting
- First content line of every `.md` is the language switcher: root `🌐 **English** · [فارسی](fa/<file>.md)`; in `fa/` `🌐 [English](../<file>.md) · **فارسی**`. New languages append to this header in every file, every language.
- Image paths: `asset/…` at root, `../asset/…` under `<lang>/`. Append `</br>` after an image line when a break is wanted.
- Headings: `#` H1 title (topic emoji allowed), `##` sections, `###` numbered sub-steps. Emoji are never translated.

## Audience
- Default reader: an educated adult (often a master's degree) with no medical training, curious about how the body works.
- Explain every technical or medical term on first use; don't avoid the term, define it.
- Pair every recommended action with its "why": the mechanism in the body, or in transmission, that makes it work.
- Clarity wins over playfulness wherever they conflict, and always in safety-critical passages (warning signs, emergency steps).

## Voice
- Conversational, first-person, slightly playful. Translations preserve tone — don't formalize.
- Technical terms stay in Latin script in all languages; Persian keeps established transliterated loanwords.

## Sourcing (new policy — applies to all new/revised chapters)
- Every empirical health claim must be traceable to a named source: WHO/major guideline, peer-reviewed research, or an explicitly flagged "reasonable inference."
- Chapters end with a `## Sources` section listing linked references.
- No prescriptive medical claims; frame as information + self-experimentation within the measurement framework of chapter Zero.
- Exception, population-level public-health guidance: steps published for the general public by CDC, WHO, or an equivalent national public-health agency may be written as directive steps ("do X"), provided each step is attributed to its source. Individual diagnosis, treatment decisions, and dosing stay out.

## Process
- Every unit of work (chapter, translation pass, tool, site change) gets a spec in `specs/` before implementation.
- One unit per PR. A chapter PR is complete only when: EN file + assets + both README indexes + `fa/` translation (or an issue tagging the translator) are done.
