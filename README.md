# Scientific Publications Workspace

A dedicated workspace for editing and preparing scientific publications, reports, presentations, and academic materials.

## Requirements

### Required
- **VS Code** with the **GitHub Copilot Chat** extension.

### Optional — NotebookLM MCP Server
The agents connect to a curated NotebookLM notebook — **[Writing for Readers: The Craft of Creating Value](https://notebooklm.google.com/notebook/f6935907-a4e8-4442-9a25-d66c51fa2885)** — which contains reference material on scientific writing craft, style, and communication.
When available, agents query this notebook automatically to inform editing decisions.

To enable this integration:
1. Configure the [NotebookLM MCP server](https://github.com/google-gemini/notebooklm-mcp) and connect it to VS Code.
2. The agents will automatically query the writing notebook when the MCP server is available.

**If the NotebookLM MCP server is not configured, the agents work fully without it** — simply paste or reference your text directly in the chat.

> Want access to the writing notebook? Ask the workspace owner to share it with you.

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
| `/analyze-narrative` | Diagnose narrative structure against OCAR, problem construction, and reader-centric frameworks |

## Editing Workflow

1. **Start a project**: `/new-project` → provide metadata.
2. **Gather context**: `/collect-information` → answer interview questions.
3. **Create structure**: `/create-skeleton` → get a template for your document type.
4. **Write/import draft**: Place your draft in `<project>/drafts/`.
5. **Analyze narrative**: `/analyze-narrative` → diagnose OCAR structure, problem construction, and reader value before line-level editing.
6. **Format for editing**: `/format-text` → one sentence per line.
7. **Edit**: Use the Scientific Editor, Language Editor, or Proofreader agents.
8. **Review changes**: Use Git diff to see exactly what changed (one sentence per line makes this trivial).
9. **Finalize**: Place final version in `<project>/output/`.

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

## Writing Frameworks

The agents and prompts are grounded in a **reader-centric model of scientific writing**: writing succeeds when it changes what the reader understands, not merely when it reports what the author knows.

Key frameworks applied throughout this workspace:

| Framework | Scope | Description |
|-----------|-------|-------------|
| **OCAR** | Paper | Opening (broad problem) → Challenge (specific gap) → Action (methods & results) → Resolution (how understanding changed, circling back to Opening) |
| **Funnel Introduction** | Introduction | Progressively narrows from broad concern → field context → knowledge gap → specific research question |
| **Uneven U** | Paragraph | Start with a claim (high abstraction) → descend to evidence → rise to a new interpretive insight |
| **Topic / Stress Positions** | Sentence | Familiar context at the sentence start; the most important new information at the end |
| **Characters & Actions** | Sentence | Grammatical subject = main actor; verb = main action. Avoid nominalizations. |
| **Gap vs. Error** | Argument | Gap: something unknown that should be known. Error: something believed that is wrong. Both must show cost to the reader. |
| **Iceberging** | Manuscript | Show research depth through implicit cues and footnotes; do not surface all data in the main text |

These frameworks are drawn from the *[Writing for Readers: The Craft of Creating Value](https://notebooklm.google.com/notebook/f6935907-a4e8-4442-9a25-d66c51fa2885)* notebook.
