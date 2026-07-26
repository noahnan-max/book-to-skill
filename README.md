# Book to Skill｜拆书Skill

把书籍从“一次性读后感”编译成可追溯、可验证、可调用、可持续迭代的方法系统。

Book to Skill is an agent skill for turning books and long-form sources into traceable knowledge packs and tested AI skills. It is designed for method, strategy, management, and professional non-fiction rather than casual plot summaries.

## What it does

Book to Skill follows seven modules:

1. **Problem Lens** — define the real problem and research questions.
2. **Source Map** — extract source structure, metadata, and quality warnings.
3. **Depth Router** — choose full, targeted, skim, or skip reading.
4. **Method Foundry** — extract frameworks, principles, cases, counter-examples, and glossary units.
5. **Evidence Gates** — test transferability, predictive power, and distinctness.
6. **Knowledge Merge** — support, refine, contradict, or extend existing concepts.
7. **Action Pack** — create a skill with triggers, steps, boundaries, tests, and source lineage.

## Output levels

| Goal | Output |
| --- | --- |
| Understand one book deeply | Note Pack |
| Build reusable knowledge | Knowledge Pack |
| Turn stable methods into an AI capability | Skill Pack |
| Compare several books | Cross-book synthesis |

## Install

Download the ZIP from `dist/`, unzip it, and copy the resulting `book-to-skill` folder into your Codex skills directory:

```text
~/.codex/skills/book-to-skill/
```

You can also copy `book-to-skill/` directly from this repository.

## Try it

```text
Use $book-to-skill to turn this management book into a traceable knowledge pack.
```

```text
Use $book-to-skill to compare these three strategy books, preserve their disagreements, and produce a tested skill only if the methods are stable.
```

## Repository structure

```text
book-to-skill/
├── SKILL.md
├── agents/openai.yaml
├── references/
│   ├── workflow.md
│   ├── data-contracts.md
│   ├── quality-gates.md
│   ├── self-test.md
│   └── strategy-profile.md
└── assets/templates/
```

## Quality and safety

- Keep raw copyrighted text local by default.
- Use short source anchors instead of redistributing full passages.
- Reject generic, unsupported, or redundant method units.
- Preserve disagreements across sources.
- Exclude credentials, private IDs, absolute local paths, and confidential examples from shareable packs.

The packaged skill has passed structure validation, template parsing, forbidden-term scanning, ZIP integrity checks, and validation after extraction.

## License

No open-source license has been selected yet. Public availability alone does not grant reuse, modification, or redistribution rights.
