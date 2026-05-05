---
description: "Generate a concise summary of all project information for quick reference. Reads project files, notes, and drafts to produce a single-page briefing document."
name: "Generate Summary"
agent: "agent"
argument-hint: "Project folder name to summarize"
---

# Generate Project Summary

Create a quick-reference summary document for a project by synthesizing all available information.

## Steps

1. **Scan the project folder**: Read `PROJECT.md`, all files in `notes/`, and any drafts in `drafts/`.

2. **Generate `notes/SUMMARY.md`** with the following sections:

   ```markdown
   # Project Summary: <Title>
   *Generated: <date> — Update by re-running this prompt*

   ## At a Glance
   - **Type**: <document type>
   - **Target**: <venue>
   - **Deadline**: <date>
   - **Status**: <current status>
   - **Word count**: <if draft exists, approximate word count>

   ## Core Narrative
   <2-3 sentences capturing the central story: problem → approach → key finding → significance>

   ## Key Points
   1. <Most important point>
   2. <Second most important point>
   3. <Third most important point>

   ## Structure Overview
   <List of sections/chapters with one-line description of each and current status (drafted/outlined/needed)>

   ## Strengths
   - <Key strength of the work>

   ## Areas Needing Attention
   - <Area that needs work, with specific note>

   ## Key Terms & Definitions
   | Term | Definition/Usage |
   |------|-----------------|
   | <term> | <how it's used in this project> |

   ## References to Key Literature
   - <Most important references and why they matter>

   ## Open Questions
   - <Unresolved items or decisions pending>
   ```

3. **Print the summary** to chat for immediate reference.

4. **Note**: If information is insufficient for any section, mark it as `[TO BE COMPLETED]` and suggest running the `/collect-information` prompt.
