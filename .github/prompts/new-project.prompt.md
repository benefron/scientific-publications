---
description: "Create a new scientific publication project in the workspace. Sets up folder structure, collects initial project metadata, and creates a PROJECT.md file."
name: "New Project"
agent: "agent"
argument-hint: "Project name and type (e.g., 'protein-folding-nature journal paper')"
---

# New Project Setup

Create a new sub-project folder in this workspace for a scientific publication, report, or presentation.

## Steps

1. **Ask the user** for the following information (skip any they've already provided):
   - **Project name**: A short descriptive name (will become the folder name in kebab-case).
   - **Document type**: Journal paper, conference paper, review article, grant proposal, report, presentation, poster, thesis chapter, or other.
   - **Target venue**: Journal name, conference, funding body, or audience.
   - **Working title**: The current working title of the submission.
   - **Authors**: List of co-authors and affiliations.
   - **Deadline**: Submission deadline if known.
   - **Key topics/keywords**: Main subject areas and keywords.
   - **Brief description**: 2-3 sentences on what this work is about.

2. **Create the folder structure**:
   ```
   <project-name>/
   ├── drafts/           # Working drafts
   ├── resources/        # References, data, figures, supplementary materials
   ├── notes/            # Author notes, reviewer comments, meeting notes
   └── output/           # Final polished versions for submission
   ```

3. **Create `PROJECT.md`** in the project root with all collected metadata, formatted as:
   ```markdown
   # <Working Title>

   ## Project Info
   - **Type**: <document type>
   - **Target**: <venue>
   - **Deadline**: <date or TBD>
   - **Authors**: <list>
   - **Status**: Draft

   ## Description
   <brief description>

   ## Keywords
   <keywords>

   ## Revision History
   | Date | Action | Notes |
   |------|--------|-------|
   | <today> | Project created | Initial setup |
   ```

4. **Confirm** the setup to the user and suggest next steps (e.g., adding a first draft, collecting references, running the collect-information prompt).
