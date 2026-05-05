---
description: "Create a document skeleton or template for a specific output type (journal paper, conference paper, review, grant proposal, report, presentation, poster). Generates the structural outline with section headings, guidance notes, and formatting requirements."
name: "Create Skeleton"
agent: "agent"
argument-hint: "Project name and document type (e.g., 'nature-paper journal article' or 'nsf-grant proposal')"
---

# Create Document Skeleton

Generate a structured template/skeleton for a specific document type within a project.

## Steps

1. **Identify the project**: Determine which project folder this is for. Read `PROJECT.md` for context.

2. **Determine the document type** (ask if not specified):
   - Journal article (and which journal/style if known)
   - Conference paper
   - Review article
   - Grant proposal
   - Technical report
   - Presentation (slide deck outline)
   - Poster
   - Thesis chapter
   - Letter/correspondence
   - Response to reviewers

3. **Generate the skeleton** in `drafts/<type>-skeleton.md` with:
   - All required sections for the document type with proper headings.
   - Brief guidance notes under each section explaining what belongs there (as HTML comments `<!-- ... -->` so they don't appear in output).
   - Placeholder text indicating expected content and approximate length.
   - Formatting notes specific to the venue if known.

4. **Common templates**:

   ### Journal Article
   ```
   Title, Authors, Affiliations, Abstract, Keywords,
   Introduction [OCAR: Opening → Challenge],
   Methods [OCAR: Action], Results [OCAR: Action],
   Discussion [OCAR: Resolution — circles back to Opening],
   Conclusion, Acknowledgments, References, Supplementary Materials
   ```
   > **OCAR note**: The Introduction should funnel from broad context (Opening) to a specific knowledge gap (Challenge). The Discussion/Conclusion should resolve the Challenge and return to the Opening’s broader significance.

   ### Review Article
   ```
   Title, Abstract, Introduction/Scope, Literature Search Strategy,
   Thematic Sections, Synthesis/Discussion, Future Directions,
   Conclusion, References
   ```

   ### Grant Proposal
   ```
   Title Page, Project Summary, Specific Aims,
   Significance, Innovation, Approach/Research Plan,
   Timeline, Budget Justification, References, Biosketches
   ```

   ### Conference Paper
   ```
   Title, Abstract, Introduction, Related Work,
   Methodology, Results, Discussion, Conclusion, References
   ```

   ### Presentation Outline
   ```
   Title Slide, Motivation/Problem, Background,
   Approach, Key Results (per finding), Discussion,
   Summary/Takeaways, Acknowledgments, Questions
   ```

   ### Response to Reviewers
   ```
   Cover Letter, Reviewer 1 (point-by-point),
   Reviewer 2 (point-by-point), ..., Summary of Changes
   ```

5. **Include venue-specific requirements** if the target venue is known (word limits, section requirements, formatting guidelines).

6. **Confirm** creation and suggest populating the skeleton using the scientific editor or by running the collect-information prompt first.
