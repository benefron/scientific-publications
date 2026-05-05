---
description: "Create or update a cross-project reference document for shared context, terminology, and style conventions used across multiple projects in the workspace."
name: "Cross Reference"
agent: "agent"
argument-hint: "Describe what shared context to create or which projects to cross-reference"
---

# Cross-Project Reference

Create or update a shared reference document that captures common context, terminology, style decisions, and conventions used across multiple projects in this workspace.

## Steps

1. **Scan existing projects**: List all project folders in the workspace. Read each project's `PROJECT.md` and `notes/SUMMARY.md` (if they exist).

2. **Identify shared elements**:
   - Common terminology and definitions used across projects.
   - Shared methodologies or techniques.
   - Recurring themes or research questions.
   - Common co-authors or collaborators.
   - Style preferences established in previous projects.
   - Abbreviations and their definitions.

3. **Create or update `CROSS-REFERENCE.md`** in the workspace root:

   ```markdown
   # Cross-Project Reference
   *Last updated: <date>*

   ## Active Projects
   | Project | Type | Venue | Status | Deadline |
   |---------|------|-------|--------|----------|
   | [<name>](./<folder>/) | <type> | <venue> | <status> | <date> |

   ## Shared Terminology
   | Term | Definition | Used In |
   |------|-----------|---------|
   | <term> | <standard definition> | <project list> |

   ## Style Conventions
   - **Spelling**: <American/British English>
   - **Oxford comma**: <yes/no>
   - **Numbers**: <spell out below ten / always numerals / etc.>
   - **Abbreviations**: <define at first use per section / per document>
   - <other conventions established>

   ## Common Abbreviations
   | Abbreviation | Full Form |
   |-------------|-----------|
   | <abbr> | <full form> |

   ## Shared References
   | Reference | Citation Key | Relevant To |
   |-----------|-------------|-------------|
   | <author et al., year> | <key> | <projects> |

   ## Author Information
   | Name | Affiliation | Role | Projects |
   |------|-------------|------|----------|
   | <name> | <affiliation> | <role> | <projects> |

   ## Notes
   <Any cross-cutting observations, recurring feedback from reviewers, or institutional preferences>
   ```

4. **Ask the user** about any conventions not evident from existing files (spelling preference, citation style, etc.).

5. **Report** what was found, what was added, and what needs user input.
