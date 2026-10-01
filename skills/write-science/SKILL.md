---
name: write-science
description: Structure manuscripts, grant applications, and reviewer responses in epidemiology. Section templates, statistical language, reporting guidelines. Uses write-prose for process (Kath writes; Claude scaffolds and reviews).
user-invocable: true
---

# Write science

Domain structure for scientific writing.
Process rules come from `write-prose`: scope and audience first, then D → C → B scaffolds, Kath writes the prose, review in chat.
Templates below shape the scaffolds. They are not text to fill in on Kath's behalf.

## Integrity rules

- No fabrication: never invent citations, numbers, quotes, or results. Leave `___` and ask.
- Every number in a scaffold traces to an analysis output or a source Kath provides. Note the file.
- Do not send manuscript or review text to external services without permission (confidential peer review).
- Flag claims that need a citation.

## Statistical language

| Instead of | Write |
|---|---|
| "X causes Y" | "X was associated with Y" (observational data) |
| "No effect" | "No clear evidence of a systematic difference" |
| "X significantly affected Y" | "X was associated with a [magnitude] [direction] in Y (95% CI: ...)" |
| "Proved" | "Found evidence consistent with" |
| "Failed to reach significance" | "The estimate was imprecise (95% CI: ... to ...)" |

| Term | Use precisely |
|---|---|
| Confounding | Requires a specific causal structure; use "adjustment" when structure uncertain |
| Bias | Specify type and direction; not a synonym for "error" |
| Random effects | Describe what they represent substantively |
| Accuracy | General performance; distinguish from calibration and sharpness |
| Calibration | Reliability of probabilistic predictions |
| Significance | Avoid; report estimates and CIs |

Estimates: always with uncertainty. Ratio scale for multiplicative models, absolute differences with units for additive. Unadjusted and adjusted, with adjustment set stated.
Uncertainty: separate CI width from systematic bias. Overlapping CIs do not mean no difference. Treat CIs as compatibility intervals.

## Manuscripts

Methods scaffold:
1. Design and setting
2. Data sources (one paragraph each)
3. Outcome, exposure, confounders (one paragraph each)
4. Statistical analysis, software versions, code repository
5. Sensitivity analyses

Results scaffold:
1. Sample flow
2. Descriptives (Table 1)
3. Main results, unadjusted then adjusted
4. Subgroup and sensitivity

Lead with the finding, then the evidence. "Table 1 shows..." not "as shown in Table 1".

Discussion scaffold:
1. Key findings, no new numbers
2. Comparison with literature (2-3 paragraphs)
3. Strengths and limitations: name bias type, direction, likely magnitude, what it means for interpretation
4. Implications

When analysis changes: check quoted numbers against current outputs, list sections needing updates, check figure and table numbering.

Reporting guidelines (STROBE, TRIPOD, CONSORT etc.), evidence ledgers, citation checks, authorship and declarations: see `references/` and `assets/` (from the former scientific-writing skill). Load only the file needed.

## Grant applications

Adapted from Parker Derrington (https://parkerderrington.com/catalogue/).
Reader: a panel member skimming ~72 applications in ~6 hours. The document must work at summary, skim, and full-read depth.

Ten-sentence statement of case (scaffold these as B-style blocks):

```
1  Summary:      This project will [progress on big problem] by [what it does] [novelty] [ownership].
2  Importance:   The [problem] is [importance]; [project outcome contributes].
3-5 Aims:        We need to [know | establish | develop] [what sub-project discovers].
6  Project:      The proposed project will [activity] to [outcome] in order to [progress].
7-9 Components:  We will [activity] in order to discover [same words as aim 3-5].
10 Dissemination: practical → who uses results, how, when; theoretical → which field, which next questions.
```

Sentences 7-9 repeat 3-5 word for word. Lock all ten before any prose.

Structure: Introduction (lists points) → Background (why outcomes matter, same order as Methodology) → Methodology (one objective per aim).
Importance is set by the funder's priorities. For each direct outcome note: which sentence, which citations, which funder priority.
Summary answers: problem and approach, why it matters, aims, how, applications. Introduction mirrors it.

Self-review in five minutes: summary sentence, importance sentence, aims present, project overview, aims match components word for word, dissemination consistent with importance. Fix the framework before the prose.

## Reviewer responses

1. Triage each comment: reviewer, summary, category (major methodological, major analytical, minor, editorial), section, action (accept, partly, reject with reason). Note clusters across reviewers.
2. Tracking table:
   ```
   | Status | # | Reviewer | Comment | Plan | Files |
   ```
   Group into analysis changes, text changes, supplement, response only. Suggest GitHub issues for code changes.
3. Response scaffold per comment (Kath writes the text):
   ```
   > [quoted comment]
   <!-- thanks / action taken: ___ / revised text location p_ l_ -->
   <!-- if partly or reject: reason + evidence: ___ -->
   ```
4. Analysis changes first, then text. Check numbers, figures, tables after reanalysis.

Principles: assume good intent; misunderstanding is a writing failure; address every comment; for methods challenges give reasoning, not just a citation, and run a sensitivity analysis if the concern has merit.
