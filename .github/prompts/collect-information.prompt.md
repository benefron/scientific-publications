---
description: "Gather additional information about a project through an interactive interview. Helps build context about the narrative, audience, data, methodology, and goals to improve editing and writing quality."
name: "Collect Information"
agent: "agent"
argument-hint: "Project folder name or path to collect information for"
---

# Collect Additional Project Information

Conduct an interactive interview with the user to gather deeper context about a project. This information improves the quality of editing, writing, and structural suggestions.

## Steps

1. **Identify the project**: Ask which project this is for (or infer from context). Read the project's `PROJECT.md` if it exists to understand what's already known.

2. **Ask questions in stages** (do not dump all questions at once — adapt based on answers):

   ### Stage 1: Core Narrative
   - What is the central question or problem this work addresses?
   - What is the single most important finding or contribution?
   - What is the "story" you want the reader to take away?
   - How does this work change or advance the field?
   - Is this a **Gap** problem (something not yet known, but that should be) or an **Error** problem (something currently believed that is wrong)?
   - What is the cost to the reader or the field if this question remains unanswered?
   - What is the broad opening context, and how does the paper narrow to its specific challenge? *(Maps to OCAR: Opening → Challenge)*

   ### Stage 2: Audience & Venue
   - Who is the primary audience (specialists, broad scientific community, clinicians, policymakers)?
   - What does the target venue prioritize (novelty, methodology, clinical relevance, breadth)?
   - Are there specific reviewer expectations or known reviewer preferences?
   - What is the typical style of the target venue (concise, detailed, narrative-driven)?

   ### Stage 3: Methodology & Data
   - What methods were used? Any novel approaches that need careful explanation?
   - What are the key datasets or experimental systems?
   - Are there limitations that need to be addressed transparently?
   - Any statistical considerations the editor should be aware of?

   ### Stage 4: Context & Related Work
   - What are the 3-5 most important related papers to position against?
   - Is this a follow-up to previous work by the same group?
   - Are there competing groups or contrary findings to address?
   - What gaps in the literature does this fill?

   ### Stage 5: Practical Details
   - What sections are already drafted vs. still needed?
   - Are there word/page limits or formatting requirements?
   - Are there figures/tables already prepared?
   - Any specific areas where help is most needed?

3. **Synthesize** all collected information into a `notes/context-brief.md` file in the project folder, organized by the categories above.

4. **Update `PROJECT.md`** with any new information (description, keywords, etc.).

5. **Summarize** what was learned and suggest priorities for the next steps.
