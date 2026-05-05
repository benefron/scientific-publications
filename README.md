# Scientific Publications Workspace

A dedicated workspace for editing and preparing scientific publications, reports, presentations, and academic materials.

## Getting Started

1. **Open this folder** in VS Code as your workspace.
2. Use the prompts and agents available via Copilot Chat.

## Available Agents

Select these in the Copilot Chat agent picker:

| Agent | Purpose |
|-------|---------|
| **Scientific Editor** | Full manuscript editing — structure, narrative, argumentation, clarity, and correctness |
| **Proofreader** | Final-pass error checking — grammar, spelling, punctuation, formatting |
| **Language Editor** | Prose quality — word choice, readability, rhythm, and engagement |

## Available Prompts

Type `/` in Copilot Chat to access:

| Prompt | Purpose |
|--------|---------|
| `/new-project` | Create a new project folder with structure and metadata |
| `/collect-information` | Interactive interview to gather project context |
| `/generate-summary` | Produce a quick-reference summary of a project |
| `/cross-reference` | Build shared terminology and context across projects |
| `/create-skeleton` | Generate a document template for a specific output type |
| `/format-text` | Reformat text to one-sentence-per-line for diff-friendly editing |

## Editing Workflow

1. **Start a project**: `/new-project` → provide metadata.
2. **Gather context**: `/collect-information` → answer interview questions.
3. **Create structure**: `/create-skeleton` → get a template for your document type.
4. **Write/import draft**: Place your draft in `<project>/drafts/`.
5. **Format for editing**: `/format-text` → one sentence per line.
6. **Edit**: Use the Scientific Editor, Language Editor, or Proofreader agents.
7. **Review changes**: Use Git diff to see exactly what changed (one sentence per line makes this trivial).
8. **Finalize**: Place final version in `<project>/output/`.

## Project Structure

Each project follows this layout:

```
<project-name>/
├── PROJECT.md          # Metadata, status, and revision history
├── drafts/             # Working drafts
├── resources/          # References, figures, data
├── notes/              # Context briefs, summaries, author notes
└── output/             # Final submission-ready versions
```

## Editing Standards

All edits in this workspace follow these principles:

- **Author's voice is preserved** — no rewriting unless explicitly requested.
- **One sentence per line** — for clean, reviewable diffs.
- **Every change documented** — with reason and severity (CRITICAL / MAJOR / MINOR / SUGGESTION).
- **Highest writing standards** — grammatically perfect, scientifically precise, compelling narrative.
