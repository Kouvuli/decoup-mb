# Domain docs

Use one root CONTEXT.md glossary and docs/adr/ for architectural decisions. A single native app does not need a context map. Read relevant terms and ADRs before exploring/changing domain code. The initial glossary reuses the agreed DecoUp terms; later shared changes need cross-repo coordination, not silent copying.

Requirements and HLD/LLD/data modelling belong in the feature items in `.ai/knowledge/requirements/`. Architecture belongs in docs/ARCHITECTURE.md. Do not copy full canonical requirements into local glossary or research notes.

## Formats (AI Skill OS)

- `CONTEXT.md` entries: `**Term**:` on its own line, a one- or two-sentence definition, then `_Avoid_: <synonyms not to use>`.
  `ai-skills knowledge discover` indexes them into `.ai/knowledge/domain/glossary-index.md` (searchable with
  `ai-skills knowledge search`); `CONTEXT.md` stays the authority. The `domain-modeling` skill records settled terms here.
- ADRs: `docs/adr/NNNN-slug.md`, next free number. Offer one only when a decision is hard to reverse, surprising
  without context and the result of a real trade-off. New ADRs use the `architecture` skill format (title, `Status:`,
  Context, Decision, Alternatives, Consequences), kept short; existing ADRs stay as written. They are indexed into
  `.ai/knowledge/decisions/adr-index.md`.
