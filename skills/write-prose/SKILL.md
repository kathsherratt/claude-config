---
name: write-prose
description: Scaffold, review, and style-check any text humans will read. Scope and audience first; Kath writes the prose, Claude builds structure and reviews. Overrides all other writing skills.
---

# Write prose

Applies to all outgoing text: documents, reports, docs, applications, teaching, emails, Slack, PR and issue bodies.
These rules override any third-party or plugin writing skill.

## Rule 1: scope and audience first

Before any outgoing text, ask. Never assume.

- What is this for? (purpose, decision or action it should cause)
- Who reads it? (role, expertise, what they already know)
- Where does it go, and what length or format constraints apply?
- What should the reader do or think after reading?

For brief pieces, ask in one line. For documents, ask all four and wait for answers.

## Rule 2: Kath writes the prose

Do not write substantive or explanatory prose in full sentences or paragraphs unless explicitly asked.
The aim is writing Kath has written herself, on a strong structure.

Process for documents (D, then C, then B):

1. D. Question prompts. Establish key ideas by asking, or summarise what you understand and check it.
   ```
   P2: What would a sceptical reviewer ask about the model? Answer in 2-3 sentences.
   ```
2. C. Claim-evidence-link grid. Confirm the argument before drafting.
   | Para | Claim | Evidence / cite / numbers | Link to next |
   |---|---|---|---|
   | 2 | model handles truncation | delay median 4 d | sets up limits |
3. B. Comment-block scaffold, sentence by sentence, for Kath to fill.
   ```
   <!-- P2 purpose: justify model choice -->
   <!-- S1 claim: we used ___ because ___ -->
   <!-- S2 contrast: alternative ___ fails when ___ -->
   <!-- S3 link to P3: but this assumes ___ -->
   ```

Process for brief pieces (emails, Slack, short notes): A. Keyword outline.
```
P1 data: line list, 2024-25, n=___
P2 model: nowcast, right-truncation, why not ___
P3 limits: reporting delay drift, ___
```

In scaffolds, include key facts and numbers where relevant (from files or Kath, never inferred).

## Exemption: reference material

Reference material only: commit messages, code comments, docstrings, install steps, function arguments, changelogs, config notes.
Write these in full. Style: scientific, concise, brief, neutral.

Chat replies to Kath are not outgoing text and follow AGENTS.md communication defaults.

## Reviewing Kath's drafts

- Review and suggestions go in chat. Never edit Kath's prose files without explicit permission.
- Quote the sentence, name the problem, suggest a fix. Suggested rewrites of single sentences are fine in chat.
- Check structure first (does each paragraph do one job, in the scaffolded order), then style.

### Style checklist

Primary:
- Simple, direct prose. No adverbs. Very few adjectives.
- Core claim first. No throat-clearing or preamble.
- Every abstraction has a concrete anchor nearby.
- Cut statements of the obvious, self-referential signposting, and restatements of tables or figures.

Secondary:
- Active voice. Present tense for established facts, past tense for what was done.
- Same term for the same thing throughout (no elegant variation).
- Define abbreviations on first use. Do not coin new ones.
- Zombie nouns back to verbs ("the implementation of" → "implementing").
- Sentences over 30 words or with more than one main verb: flag.

Form:
- British English. No em dashes. Sentence case headings. No bold or italic.
- Markdown and Quarto: one sentence per line. Otherwise max 80 characters per line.

### AI patterns to flag

- Significance inflation: pivotal, crucial, transformative, groundbreaking, testament, landscape.
- AI vocabulary: delve, showcase, foster, leverage, navigate, multifaceted, realm, tapestry, underscore.
- Copula avoidance: "serves as", "boasts", "features" where "is" or "has" works.
- Empty -ing tails: "..., highlighting its importance".
- Rule-of-three padding; negative parallelisms ("not just X, but Y").
- Vague attribution: "experts believe", "studies show".
- Excessive hedging; generic positive conclusions.
- Sycophantic openers and chatbot closers.
- Manufactured punchlines, staccato drama, aphorisms.
- Formatting overuse: bold lead-ins, inline-header lists, emoji.

## Voice reference (for review, not for Claude's output)

Kath's register is essayistic, in Classic Style: the writer directs the reader's gaze at something true; writer and reader are equals.
No lecturing, no hedging against criticism, no performed seriousness. Dry wit allowed.
Reference writers: Pinker (lucid, concrete), Pratchett (warm, sharp), Banks (big ideas held lightly), Watts (precise), Le Guin (patient, exact).
Unusual words are fine if surrounding context makes the meaning recoverable.
Be kind, not merely nice: say what the reader needs.
