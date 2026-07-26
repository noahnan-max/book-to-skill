# Seven-Module Workflow

Use this reference to execute a Book to Skill run. Each module produces evidence for the next; a module may stop early when its gate fails.

## 1. Problem Lens

Convert “read this book” into an explicit learning or decision problem.

Create:

- `intake.yaml`
- `research-questions.md`
- requested output level: Note Pack, Knowledge Pack, or Skill Pack

Ask or infer:

- Who will use the result?
- What recurring task, decision, or capability should improve?
- What would count as a useful method rather than an interesting idea?
- Which existing concepts or skills might overlap?
- What source rights and confidentiality rules apply?

Write three to seven research questions. Make them answerable by evidence from the source and specific enough to control reading depth.

Stop when the request is only a casual synopsis; use a normal summary workflow instead.

## 2. Source Map

Extract structure before interpretation.

Create:

- local scratch `full-text` in the safest available format
- `headings.md`
- `metadata.json`

Record:

- source type and file identity
- title and author when available
- extraction method
- character or word count
- table of contents and chapters detected
- OCR or parser warnings
- missing pages, images, tables, footnotes, or dependencies
- rights and confidentiality handling

Do not summarize at this module. If extraction is incomplete, either repair it, limit the scope, or mark the run degraded.

## 3. Depth Router

Match each research question to chapters or sections.

Create `relevance.json` with:

- question matches
- relevant chapters
- evidence for the score
- recommended depth
- skipped sections
- concrete rationale

Choose one route:

| Route | Use when |
| --- | --- |
| `full` | at least three strong question matches distributed across the book |
| `targeted` | one or two strong matches concentrated in specific chapters |
| `skim` | weak match but useful context, vocabulary, or comparison value |
| `skip` | no useful match and no distinct comparative value |

Exclude front matter, acknowledgments, copyright pages, bibliography, and index unless they directly support a research question.

## 4. Method Foundry

### 4.1 Write the single-book note

Use `assets/templates/single-book-note.md.template`.

Complete all nine sections:

1. Reader Problem Brief
2. Whole-Book Thesis
3. Argument Spine
4. Reusable Frameworks
5. Evidence Anchors
6. Differential Value
7. Boundaries and Critique
8. Potential Skill Contributions
9. Distillation Recommendation

Framework names must describe concepts, not chapter titles. Tie each framework to at least one source anchor.

### 4.2 Extract candidate units

Write `candidate-units.jsonl` with one object per line.

Use only five lanes:

| Lane | Extract |
| --- | --- |
| `framework` | structured reasoning or decision models |
| `principle` | operational rules, heuristics, or checklists |
| `case` | an example tied to a framework or principle |
| `counter_example` | misuse, failure mechanism, and warning signs |
| `glossary` | author-specific or concept-critical distinctions |

Do not promote:

- generic motivational language
- isolated anecdotes
- memorable phrases without operational value
- claims unsupported by the source
- chapter summaries disguised as frameworks

## 5. Evidence Gates

Classify every candidate with three tests:

| Test | Pass condition |
| --- | --- |
| V1 Transfer | the unit explains or transfers beyond one narrow passage |
| V2 Predict | the unit helps diagnose, anticipate, or choose in a future situation |
| V3 Distinct | the unit is not fully covered by an existing concept or common rule |

Use these statuses:

- `verified`: sufficiently supported and operational
- `rejected`: weak, generic, unsupported, or redundant
- `needs_review`: meaningful but evidence, interpretation, or uniqueness is unresolved

Convert verified units into RIAEB:

- R — source evidence
- I — interpretation
- A — prior or analogous application
- E — execution steps
- B — boundary

Create pressure tests:

- should trigger
- should not trigger
- edge case

Rejecting weak units is a successful outcome; do not optimize for unit count.

## 6. Knowledge Merge

Search current concept names, aliases, and skill descriptions before creating anything new.

Assign exactly one tag:

| Tag | Use when |
| --- | --- |
| `SUPPORTS` | confirms an existing claim without changing it |
| `REFINES` | adds a material condition, step, dimension, or boundary |
| `CONTRADICTS` | conflicts with the current synthesis |
| `NEW_SUB_ASPECT` | adds a distinct angle under an existing concept |
| `NEW_CONCEPT` | remains genuinely new after the search |

Never use “merge” as permission to erase disagreement. Record the source, contribution, decision, and reviewer status in a merge log.

For multiple books, create or update `synthesis.md` with:

1. Cross-Book Thesis
2. Source Authority Matrix
3. Shared Principles
4. Divergences and Trade-offs
5. Integrated Workflow
6. Concept Index
7. Candidate Skill Index
8. Source List
9. New-Source Integration Protocol
10. Integration History
11. Open Questions
12. Boundaries

## 7. Action Pack

Create a Skill Pack only when:

- at least one verified method has clear future triggers
- execution steps are repeatable
- boundaries and counter-examples are explicit
- source lineage can be reconstructed
- pressure tests show the method activates selectively

The final skill must include:

- a concise trigger description
- an operating contract
- an ordered workflow
- required outputs
- quality gates
- boundary behavior
- self-tests
- references containing synthesized knowledge, not raw book text
- a lineage file using `assets/templates/skill-lineage.yaml.template`

Prefer updating an existing skill when its trigger and operating contract already cover the method.

## End-of-run report

Report:

- sources processed
- output level reached
- files created or updated
- gates passed and failed
- candidates verified, rejected, and needing review
- merge tags used
- extraction or rights limitations
- open decisions
