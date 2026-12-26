# UI Refinement — an AI website design partner

This skill helps an AI agent inspect your website, discover improvements you may not have thought to request, and turn them into a practical, collaborative roadmap. It covers information hierarchy, navigation, readable content, accessibility, small interaction details, and more ambitious animation/WebGL ideas.

It is **not** a website template, a fixed visual theme, or an instruction to add every effect. It works best when the agent can actually inspect the site or its source code. Principles can apply broadly.

## Install

Copy the `ui-refinement` folder (including `SKILL.md` and the `references/` folder) into the skills location used by your AI agent. Common conventions include a project-local `.agents/skills/ui-refinement/` or `.claude/skills/ui-refinement/`; the exact location and invocation depend on your agent. Check its skill documentation. You can also provide the `SKILL.md` directly as instructions and make the reference files available alongside it.

## Use it

Example starting prompts:

- **Existing website:** “Use UI Refinement to inspect this website, identify the most valuable improvements, and propose a phased roadmap. Discuss major design decisions with me before editing.”
- **New website:** “Help me plan the hierarchy, purpose, and navigation of each page before we design the details.”
- **Polish pass:** “The structure is finished. Audit spacing, text readability, accessibility, control feedback, and mobile usability; propose concrete fixes.”
- **Creative interactions:** “Explore a few WebGL interactions that fit this site's theme. Show live references, explain tradeoffs, and help me choose.”

The skill is designed to start at your project's **current stage**. It should not force you back into planning if you already have a design you're happy with.

## What's inside

- `SKILL.md` — short operating principles and roadmap-first workflow.
- `references/ui-audit.md` — symptom-to-solution guide, accessibility tools, and loading and navigation checks.
- `references/microinteractions.md` — component details, feedback states, layouts, light/dark mode, and motion hierarchy.
- `references/webgl-ideas.md` — advanced graphics possibilities with live demos and sources.

## Contribute

**Ideas, experiments, critiques, and pull requests are welcome.** If you use this skill, I'd love to hear what it helped you discover, which recommendations worked, and where it fell short. Open an issue to share your experience or propose a technique, and submit a pull request if you want to contribute a new example, audit rule, reference, or improvement.

For new ideas, it helps to describe **the problem → the technique → why it works → when not to use it**. For interactive or visual techniques, include a demo or screenshot, source attribution, and any browser/performance or licensing considerations. Please keep the main skill concise; longer examples belong in the reference files.

All rights reserved. No license is granted for use, copying, modification, or redistribution of this repository.
