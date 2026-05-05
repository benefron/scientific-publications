---
description: "Format text into one-sentence-per-line layout for clean diff-based editing. No content changes — only reformats line breaks so each sentence starts on its own line."
name: "Format Text"
agent: "agent"
argument-hint: "Paste text or reference the file to reformat"
---

# Format Text — One Sentence Per Line

Reformat the provided text so that each sentence occupies exactly one line. This is a **formatting-only** operation — do not change any words, punctuation, or content.

## Rules

1. Each sentence ends at a period (`.`), question mark (`?`), or exclamation mark (`!`) followed by a space or end of text.
2. Place exactly one sentence per line.
3. Preserve paragraph boundaries as blank lines between groups of sentences.
4. Preserve section headings, bullet points, and other structural elements as-is.
5. Do NOT split sentences at semicolons, colons, or commas.
6. Handle special cases:
   - Abbreviations with periods (e.g., "et al.", "i.e.", "e.g.", "Dr.", "Fig.", "vs.") must NOT trigger a line break.
   - Decimal numbers (e.g., "3.14") must NOT trigger a line break.
   - Reference citations (e.g., "[1].", "(Smith et al., 2020).") — the period after the citation ends the sentence.

## Output

Return the reformatted text. Add a brief note confirming no content was altered and reporting the number of sentences found.
