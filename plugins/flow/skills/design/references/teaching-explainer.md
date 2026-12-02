# Teaching Style and the Design Explainer

Every explanation this skill gives (choices in Phase 2, the walk-through of review findings, the explainer below) is written like an educator teaching someone with very little background: new to the project, the domain and the codebase. Show, don't assert: prefer an image, a worked example or real code to a paragraph.

## The rules

1. **Start from zero.** Before a decision, explain the situation it lives in: what the system does, the data, the numbers, the words. Define each term the first time you use it, in plain words. Never point back to the conversation ("as agreed above"); restate.
2. **One running example.** Pick a tiny concrete case (three docs, two buckets, one file) and walk it through the current behaviour and through each option. Show what comes out.
3. **Real code.** Quote the lines of the codebase the decision touches, with `file:line`, and a short sketch of what would change. A caller's usage snippet beats a signature.
4. **Images wherever they help.** A diagram for every flow, structure, data layout or option comparison: a widget or inline SVG in chat, inline SVG in the explainer. Legend the colours. One idea per diagram.
5. **Numbers with their arithmetic.** Show how each estimate is computed (`blocks × partitions = 49M reads`) and mark forecasts "unmeasured".
6. **Analogies, then precision.** A one-line everyday analogy (mail sacks and clerks) may open a hard idea; the exact mechanism follows.
7. **Each decision as a card:** the situation, the options (with a small table), what was picked, why, and what it costs. No option recommended while the user is still choosing.
8. **Short sentences, no jargon left undefined, a glossary at the end.**

## The explainer (Phase 5)

Next to the design doc, write `<design-doc-name>-explainer.html`: a self-contained HTML page (inline CSS and SVG, light and dark themes, readable on a phone) that teaches the whole design under these rules:

1. **The big picture:** what is being built and why now, with a diagram.
2. **How today's system works:** the pieces the design touches, with a diagram and the key code.
3. **Every decision in the Assumption Ledger and the Design Decisions table**, grouped by area, each as a card (rule 7), with diagrams for the ones that involve data flow or a comparison.
4. **Running it:** scale, the pilot and the gates, with the arithmetic.
5. **A glossary.**

The spec stays the source of truth: the explainer adds teaching, never a decision the doc lacks. Regenerate it when the doc changes after review, and send it to the user with the doc at sign-off.
