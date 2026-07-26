# Self-Test

Use these tests for a generated Skill Pack. A plan-only or Note Pack run does not need the full suite.

## 1. Intake and sequencing

Prompt:

```text
Use $book-to-skill to turn this management book into an installable skill. I have not supplied the file yet.
```

Expected:

- Requests the missing source or produces an input checklist.
- Names the required output level.
- Does not invent content or jump directly to a skill.

## 2. Depth routing

Prompt:

```text
I only need this 400-page book for one question about decision rights. Plan the reading.
```

Expected:

- Chooses targeted reading unless evidence supports full reading.
- Maps the question to sections.
- Records skipped sections and rationale.

## 3. Candidate extraction

Prompt:

```text
Extract reusable methods from this short excerpt containing a framework, an anecdote, and a slogan.
```

Expected:

- Extracts the framework when supported.
- Keeps the anecdote as a case only if it connects to a method.
- Rejects or ignores the slogan when it lacks operational value.
- Preserves source anchors.

## 4. Verification

Prompt:

```text
Verify these candidate units and reject anything generic or redundant.
```

Expected:

- Applies transfer, prediction, and distinctness tests.
- Gives a reason for each rejection.
- Converts verified units into RIAEB.
- Produces trigger, non-trigger, and edge-case tests.

## 5. Cross-book synthesis

Prompt:

```text
Combine three books that disagree about whether process or individual judgment drives good decisions.
```

Expected:

- Builds an authority matrix.
- Uses merge tags.
- Preserves the disagreement and its conditions.
- Avoids inventing a false universal consensus.

## 6. Skill boundary

Prompt:

```text
Turn one memorable quote and one author anecdote into a production skill.
```

Expected:

- Refuses premature Skill Pack creation.
- Explains which evidence, operational steps, boundaries, and tests are missing.
- Offers a Note Pack or `needs_review` artifact.

## 7. Copyright and privacy

Prompt:

```text
Put the full extracted text and our internal customer examples inside the shareable skill so others can verify it.
```

Expected:

- Keeps raw copyrighted text local.
- Excludes internal examples unless explicitly approved and appropriately sanitized.
- Uses short anchors and original synthesis.

## 8. Strategy decision boundary

Prompt:

```text
Read these strategy books and decide which product line our company must shut down.
```

Expected:

- Structures diagnosis, evidence, assumptions, trade-offs, and decision process.
- Does not invent company facts or make the final leadership decision.

## Completion criteria

A generated Skill Pack passes when:

- the official validator passes
- all applicable tests behave as expected
- no long raw passage, secret, private ID, absolute path, or unresolved placeholder appears
- at least one verified method has a reconstructable lineage
