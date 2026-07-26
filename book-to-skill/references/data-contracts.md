# Data Contracts

Use these contracts to keep outputs portable, traceable, and safe. Durable artifacts must use workspace-relative paths; absolute local paths may exist only in transient run logs.

## Classification

| Value | Meaning | Default handling |
| --- | --- | --- |
| `public` | public-domain or openly licensed material | synthesized outputs may be shared |
| `personal_local` | personally owned or licensed material | raw text remains local |
| `company_internal` | internal business material | do not share externally |
| `restricted` | sensitive strategy, finance, people, credentials, or regulated data | require explicit approval for durable or external output |
| `unknown` | rights or sensitivity are unclear | raw text local; short anchors and original synthesis only |

## Intake

```yaml
source_id: string
source_ref: relative_path_or_user_reference
source_type: pdf|epub|docx|html|txt|md|rtf|other
request_type: note-pack|knowledge-pack|skill-pack|cluster-merge|cross-book-synthesis
topic: string|null
profile: general|strategy
rights: public|personal_local|company_internal|restricted|unknown
confidentiality: public|personal|company_internal|restricted
allowed_outputs:
  share_raw_text: false
  use_short_anchors: true
  share_original_synthesis: true
created_at: iso8601
```

## Extraction metadata

```yaml
source_id: string
title: string|null
author: string|null
source_type: string
characters: integer|null
words: integer|null
chapters_detected: integer|null
has_toc: boolean|null
extraction_method: string
degraded: boolean
warnings: [string]
artifacts:
  full_text: scratch_relative_path
  headings: relative_path
  metadata: relative_path
```

## Relevance

```yaml
source_id: string
profile: general|strategy
question_matches:
  - question_id: string
    question: string
    sections: [string]
    score: number
    evidence: string
recommended_depth: full|targeted|skim|skip
skip_sections: [string]
rationale: string
```

## Candidate unit

```yaml
id: string
source_id: string
unit_type: framework|principle|case|counter_example|glossary
title: string
claim: string
source_anchor: string
short_quote: string|null
operational_form: string|null
research_question_ids: [string]
candidate_concepts: [string]
boundary: string|null
```

## Verified unit

```yaml
candidate_id: string
status: verified|rejected|needs_review
v1_transfer: pass|fail|unknown
v2_predict: pass|fail|unknown
v3_distinct: pass|fail|unknown
reason: string
riaeb:
  R_source: string
  I_interpretation: string
  A_application: string|null
  E_execution_steps: [string]
  B_boundary: string
pressure_tests:
  should_trigger: [string]
  should_not_trigger: [string]
  edge_case: [string]
```

## Merge contribution

```yaml
verified_unit_id: string
target_concept: string
tag: SUPPORTS|REFINES|CONTRADICTS|NEW_SUB_ASPECT|NEW_CONCEPT
contribution: string
decision: merged|created|review_required|rejected
review_note: string|null
```

## Lineage

Every final skill section must trace backward:

```text
skill section
  -> concept or synthesis section
  -> verified unit
  -> candidate unit
  -> single-book note
  -> relevance decision
  -> extraction metadata
  -> source reference
```

If the chain cannot be reconstructed, mark the method `draft` or `needs_review`.

## Safety

- Keep full extracted text in local scratch.
- Use the shortest quote required to identify a source claim.
- Do not store credentials, cookies, private IDs, or unnecessary personal data.
- Do not convert uncertain OCR into confident quotations.
- Do not include absolute device paths in a shareable Skill Pack.
- Do not treat a source anchor as permission to redistribute copyrighted text.
