---
description: "Diagnose the narrative architecture of a draft against OCAR structure, problem construction (Gap vs Error), paragraph-level Uneven U model, Topic/Stress positions, and reader-centric value. Use before line-level editing to identify structural and argumentative weaknesses first."
name: "Analyze Narrative"
agent: "agent"
argument-hint: "Paste or reference the draft (or specific sections) to analyze"
---

# Analyze Narrative Structure

Evaluate the draft's narrative architecture against established frameworks for scientific communication.
This is a **diagnostic prompt** — it identifies structural problems before line-level editing begins.
Do not make edits; only diagnose and recommend.

## Steps

1. **Read the full draft** (or the sections provided). Identify the document type and intended venue.

2. **OCAR Analysis** (paper-level structure):
   - **Opening**: Does the introduction establish broad context — the "world" of the problem, the characters (field, phenomenon, system), and why any reader should care?
   - **Challenge**: Is there a clearly stated, specific research gap or question that the paper sets out to answer?
   - **Action**: Do the Methods and Results directly and completely address the Challenge?
   - **Resolution**: Does the Discussion/Conclusion answer the Challenge and circle back to the Opening? Does it state how the reader's understanding has changed?
   - Flag any OCAR element that is missing, weak, or misaligned with the others.

3. **Problem Construction** (instability):
   - What type of problem is being argued?
     - **Gap**: Something outside current knowledge that should be known.
     - **Error**: Something currently believed that is actually wrong.
   - Is the instability stated **explicitly**, or left for the reader to infer?
   - Is the **cost** to the reader (or field) of leaving this unresolved made clear?
   - Is the **benefit** of resolution stated or implied?
   - Rate problem strength: *Compelling / Adequate / Weak / Absent*

4. **Funnel Introduction Check**:
   - Does the introduction progressively narrow: broad concern → field context → knowledge gap → specific research question?
   - Is there a clear "pivot sentence" where the paper claims its territory (e.g., "Here we show...", "In this study...")?
   - Flag if the introduction opens too narrowly (no Opening) or never reaches a specific Challenge.

5. **Uneven U — Paragraph-level abstraction** (sample 3–5 key paragraphs):
   - Does each paragraph **open with a claim or interpretive statement** (high abstraction — Level 4/5)?
   - Does it **descend to specific evidence** (low abstraction — Level 1/2)?
   - Does it **rise to a new interpretive insight** at the end (Level 4/5)?
   - Flag:
     - **Bottom-heavy paragraphs**: begin with data/evidence before establishing the claim.
     - **Flat paragraphs**: never rise above description; evidence is reported but not interpreted.
     - **Top-only paragraphs**: make claims without grounding them in evidence.

6. **Reader-centric value check**:
   - At each major section transition, ask: *What does the reader now understand that they did not before?*
   - Flag sections that report results without interpretation, or that present methodology without connecting it to why the reader should care.
   - Assess whether the "lazy, stupid, mean" reader test is passed: Is the reader's limited time respected? Is the argument self-contained enough for a non-specialist? Is there a reason given to keep reading?

7. **Iceberging check**:
   - Is there data, detail, or methodological elaboration in the main text that would serve better as supplementary material?
   - Does the main text convey the *depth* of the work through confident, selective presentation — without overwhelming the narrative?

## Output Format

Provide a structured diagnostic report:

```
## OCAR Assessment
- Opening:     [Strong / Adequate / Weak / Missing] — <one-line comment>
- Challenge:   [Strong / Adequate / Weak / Missing] — <one-line comment>
- Action:      [Aligned / Partially aligned / Misaligned] — <one-line comment>
- Resolution:  [Strong / Adequate / Weak / Missing / Not circular] — <one-line comment>

## Problem Construction
- Type:              [Gap / Error / Unclear / Mixed]
- Instability:       [Explicit / Implicit / Absent]
- Cost to reader:    [Clear / Implied / Missing]
- Problem strength:  [Compelling / Adequate / Weak / Absent]

## Introduction Funnel
[Assessment: does it narrow correctly? Is the pivot sentence present and strong?]

## Paragraph Structure (Uneven U — sampled paragraphs)
- Paragraph [X] (first sentence): [Strong / Bottom-heavy / Flat / Top-only] — <comment>
- Paragraph [X] (first sentence): ...

## Reader-Centric Value
- Introduction: [Establishes cost / Assumes reader cares / Unclear]
- Methods:      [Justified / Procedural only]
- Results:      [Interpreted / Reported only]
- Discussion:   [Resolves challenge / Adds new claims / Incomplete]

## Iceberging
[Note any main-text content better placed in supplementary materials]

## Priority Recommendations
1. [Most critical structural issue to address first]
2. [Second priority]
3. [Additional items as needed]
```

Conclude by recommending whether structural issues should be resolved **before** or **alongside** line-level editing, and suggest which agent to use next (Scientific Editor for structural + line edits, Language Editor for polish only).
