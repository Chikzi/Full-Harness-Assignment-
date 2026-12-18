---
name: queens-domain-decisions
description: Clarify Queens-sale prediction terminology and keep A3 decisions, labels, and address/date features consistent.
---

# Queens Domain Decisions

Use this skill when adding or revising an A3 decision, glossary term, label rule, or feature definition.

1. Read `GLOSSARY.md` and the current stage route.
2. State the term or decision precisely, including time boundary and source fields where relevant.
3. Test it against one concrete edge case (for example a same-lot repeat sale, ZIP mismatch, or a proposed date at a comparison-window boundary).
4. Update the glossary only for stable shared language. Put modeling choices and their rationale in `A3.md`, not in the glossary.
5. Check that the decision preserves prediction-time availability and does not use information from the sale being predicted.

Keep the result short. Do not install tools, invent data evidence, or make implementation choices that the A3 decision has not settled.
