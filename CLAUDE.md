# NDIS housing navigator

A guided navigator that helps a person with disability, or someone helping them, work out realistic housing and support pathways, what might be funded, what evidence they may need and what to do next. It is a decision-and-action tool, not an information site. The full product spec (journey, content model, visual design, writing style) is in `docs/PRODUCT.md`; read the part you need.

## What matters most
- It never decides eligibility or promises funding. Say "may be worth exploring" and "the NDIS makes the final decision", because a wrong promise can hurt a real family.
- Pathway matching is deterministic rules outside React, with tests, never an LLM. Every result explains why it appears, what is uncertain and what to do next, with its official source.
- Start from the person's goals and functional needs, not diagnosis or NDIS jargon. Spell out a term before its acronym.
- Questions adapt to who is using it (self, parent, carer, family, professional) through shared copy helpers, not duplicated pages.
- Plain English, one question at a time, "I'm not sure" always allowed. WCAG AA.
- Never invent NDIS rules, processes or funding amounts: a claim the structured content can't support is marked as needing verification, and a provider's site is never a source for NDIS policy. Keep housing, support, provider and funding as separate dimensions. Australian English.

## Working here
Next.js + TypeScript + Tailwind + zod + Zustand, answers in localStorage only. Add a database, CMS or AI dependency only when a feature truly needs one. Decision-engine changes come with updated Vitest tests; key journeys have Playwright tests. Run lint, typecheck and tests before calling work done.

## Plans
When I ask for a plan, or before a change that touches more than a few files, write the plan as one self-contained HTML file in `plans/` (for example `plans/2026-12-20-login-gate.html`) and tell me its path, instead of a long Markdown reply. Lead with a short summary, then numbered steps, a table of the files you'll change, and risks and open questions last. Use simple inline CSS and no external scripts or fonts, so it opens straight from disk. Wait for my go before building.
