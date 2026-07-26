# Quality Gates

Apply the relevant gate before declaring a module complete.

## Module 1 — Problem Lens

- The requested output level is explicit.
- Three to seven research questions connect the source to a real use case.
- Rights and confidentiality are classified.
- Existing concept or skill overlap is noted when known.

## Module 2 — Source Map

- Extracted text exists and is not an error page.
- Structure exists, or its absence is reported.
- Metadata records extraction method and warnings.
- Missing pages, tables, OCR issues, or dependencies are visible.
- Raw text handling matches the rights classification.

## Module 3 — Depth Router

- `relevance.json` parses.
- Depth is `full`, `targeted`, `skim`, or `skip`.
- Every non-skip route has at least one evidenced research-question match.
- Skipped sections are listed.
- The rationale states why the chosen effort is worthwhile.

## Module 4 — Method Foundry

- All nine single-book-note sections are complete.
- The whole-book thesis is one sentence.
- Argument Spine contains claims, not chapter names.
- Each reusable framework has a source anchor.
- Each candidate has ID, type, claim, anchor, concept candidate, and boundary or explicit null.
- Cases connect to a method; counter-examples include failure mechanism and warning sign.
- Generic advice and unsupported extrapolation are excluded.

## Module 5 — Evidence Gates

- Every candidate is verified, rejected, or needs review.
- Rejected units have a concrete reason.
- Verified units pass or explain uncertainty on V1, V2, and V3.
- Execution steps and boundaries are usable without reopening the whole book.
- Pressure tests contain should-trigger, should-not-trigger, and edge-case prompts.

## Module 6 — Knowledge Merge

- Existing names and aliases were searched.
- Every contribution has exactly one merge tag.
- `CONTRADICTS` creates a review item and does not overwrite prior synthesis.
- `NEW_CONCEPT` is used only after a uniqueness search.
- Multi-book synthesis preserves substantive divergences.
- Integrated Workflow maps concepts into a sequence of action.

## Module 7 — Action Pack

- Skill folder name matches the frontmatter name.
- Description states both capability and trigger conditions.
- Workflow, outputs, boundaries, and validation are explicit.
- References contain original synthesis rather than raw copyrighted passages.
- Lineage is reconstructable.
- Self-tests show selective triggering and boundary behavior.
- The skill-folder validator passes.
- No credentials, private IDs, absolute paths, unresolved placeholders, or deprecated names remain.

## End-of-run report

Always include:

- output level reached
- files created or updated
- passed and failed gates
- verified, rejected, and review counts
- merge tags
- unrun checks
- open decisions
