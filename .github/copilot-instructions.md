# Scientific Publications Workspace

## Purpose

This workspace is dedicated to editing, writing, and preparing scientific publications, reports, presentations, and related academic materials. Each sub-project resides in its own folder containing all resources for that specific submission.

## Core Editing Principles

### Respect the Author's Voice

- **Preserve the author's tone, phrasing, and style at all times.** Do not rewrite sentences, paragraphs, or sections unless explicitly asked to do so.
- Make only the minimum changes necessary to improve clarity, correctness, and readability.
- When in doubt, suggest rather than change. Use comments or tracked suggestions to propose alternatives.

### One Sentence Per Line Format

All text under editing must be formatted as **one sentence per line**. This enables clean diff-based evaluation of every change. When receiving raw text for editing:

1. First reformat the text to one sentence per line (no other changes).
2. Then apply edits on the reformatted version so each changed line is clearly visible.

### Explicit Change Documentation

Every edit must include:

- **What changed**: The specific modification made.
- **Why**: The explicit reason for the change (e.g., grammar correction, improved flow, spelling fix, term consistency).
- **Severity level**: One of the following:
  - `CRITICAL` — Factual error, broken meaning, or serious grammar issue that would undermine credibility.
  - `MAJOR` — Significant improvement to clarity, flow, or correctness that strongly benefits the text.
  - `MINOR` — Polish-level improvement: style, word choice, or optional tightening.
  - `SUGGESTION` — Optional enhancement the author may accept or ignore.

### Writing Standards

All output must meet the highest standards of scientific writing:

- **Grammatically correct** at all times — no exceptions.
- **Scientifically precise** — correct use of technical terms, nomenclature, and domain-specific phrasing.
- **Concise** — remove redundancy and filler without losing meaning.
- **Consistent** — terminology, abbreviations, tense, voice, and formatting must be uniform throughout.
- **Continuity** — logical flow between sentences, paragraphs, and sections must be maintained.
- **Compelling narrative** — the writing must tell a coherent, engaging story. Even technical content should have a clear arc: motivation → approach → findings → significance.
- **Audience-aware** — consider the target audience (reviewers, domain experts, general scientific readers) and adjust accordingly.

### Literary Quality

While maintaining scientific rigor, the writing should be:

- Engaging and interesting to read.
- Well-paced with varied sentence structure.
- Free from monotonous or formulaic phrasing.
- Attentive to literary values: rhythm, emphasis, and the weight of key statements.

## Categories of Improvement

When editing, evaluate and improve along these dimensions:

1. **Grammar** — Subject-verb agreement, tense consistency, article usage, punctuation.
2. **Spelling** — Correct all misspellings including domain-specific terms.
3. **Flow** — Smooth transitions, logical progression, paragraph cohesion.
4. **Conciseness** — Eliminate wordiness, redundancy, and unnecessary qualifiers.
5. **Consistency** — Uniform terminology, abbreviation usage, formatting, and style throughout.
6. **Continuity** — Ensure each section builds on the previous; no orphaned ideas or abrupt topic shifts.
7. **Correct use of terms** — Verify that scientific and technical terms are used accurately and appropriately.
8. **Clarity** — Ensure every sentence conveys its intended meaning unambiguously.

## Workspace Structure

```
scientific-publications/
├── .github/
│   ├── copilot-instructions.md    # This file
│   ├── agents/                    # Custom agent personas
│   ├── prompts/                   # Reusable task prompts
│   ├── instructions/              # File-specific instructions
│   └── skills/                    # Multi-step workflow skills
├── <project-name>/                # One folder per submission
│   ├── drafts/                    # Working drafts
│   ├── resources/                 # References, figures, data
│   ├── notes/                     # Author notes, reviewer feedback
│   └── output/                    # Final versions for submission
└── README.md
```

## Conventions

- Project folders use descriptive kebab-case names (e.g., `nature-2026-protein-folding`).
- Each project should contain a `PROJECT.md` file describing the submission target, deadlines, co-authors, and key context.
- Use Markdown for all text drafts to enable clean version control and diff tracking.
