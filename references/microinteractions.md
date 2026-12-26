# Microinteractions & Visual Detail Library

Choose details in service of the page's mood and purpose. Inspect the existing components before proposing replacements.

## Interaction states to check

| Component | Details worth inspecting |
| --- | --- |
| Main CTA | Is the action clear and visually prominent? On hover, a slight lift, warmer glow, or directional arrow movement may help. On press, a little compression or tighter shadow can make it tactile. |
| Secondary action | Does it remain visibly quieter? Consider a subtle border/contrast change rather than mimicking the main CTA. |
| Navigation | Is the current page clear? Can hover underline grow softly while the active underline stays? Is navigation immediate? |
| Contact or utility action | An understated outline may brighten on hover. Avoid creating a second competing primary CTA. |
| Informational badges | Reduce saturated backgrounds or glowing borders if every tag draws attention. Don't imply clickability if there is no action. |
| Icon-only links | Keep the graphic small and clean but provide adequate hit areas, accessible names, clear focus, and subtle hover feedback. |
| Expandable sections | Keep the key fact visible; reveal explanation or related information when expanded. Show open/closed state. |
| Forms | Provide required/invalid cues, progress feedback, confirmation, and recovery from errors. Prevent accidental loss of work when feasible. |
| Long pages | Consider scroll progress or cues only when they help orientation. Avoid continuously moving decorations alongside reading content. |

## Surface and hierarchy ideas

- A gentle gradient behind words over a complex image can protect readability without looking like a panel.
- A thin illuminated divider, border edge, or icon can create a small moment of discovery. Glows are more effective when rare.
- Transparency, blur, texture, and subtle shadows can make elements feel part of their environment—but too many layers make the interface muddy.
- Consistent icon sizing, text alignment, spacing, line length, and whitespace often matter more than adding decoration.
- Make important information scannable before providing deep explanation. Use actual diagrams or real data rather than dashboard-shaped filler.

- Behind long-form text, use a darker, softer, or less detailed version of a busy background.
- Avoid a blinking text cursor on content that can't be edited; it suggests an input field.
- Scrollbars can be styled to suit the site, but keep them visible and usable. Don't remove them from scrollable areas.

## Light and dark mode

When a site offers both, follow `prefers-color-scheme` by default, let visitors override it, and remember their choice. Define colors as shared tokens rather than page-by-page overrides, and set `color-scheme` so native controls and scrollbars match. Check contrast, images, shadows, and focus rings in each theme; inverting the colors is rarely enough. A site whose identity depends on one theme may reasonably keep just one.

## Vary layouts by purpose

Each page can reveal something different while navigation, typography, color, and components stay the same. Choose a layout for the content, not for novelty:

- **Timeline:** progress, history, or a sequence of steps.
- **Visual gallery:** large imagery with brief supporting text in an asymmetric grid.
- **Editorial:** strong type and deliberate asymmetry for stories, case studies, and articles.
- **Interactive lab:** playful, hands-on experiments; the best place to loosen layout rules.
- **Minimal:** generous negative space around a single message or task.

## Match motion to intent

- **Ambient:** slow scene life, such as subtle light shifts or moving weather; independent of user attention.
- **Invited:** a small ripple or material response to pointer movement, a timeline glow following scroll progress, or a concept map opening when chosen.
- **Easter egg:** a tiny unusual reaction that rewards careful looking, such as an animal glancing toward the pointer or a lantern brightening when explored.
- **Signature:** one particularly memorable environment or transition; should not delay ordinary navigation or overwhelm the rest of the site.

Check all movement with reduced-motion enabled. Make important interactions usable with keyboard and touch. Ask whether each effect improves comprehension, affordance, orientation, or delight—and whether its visual intensity fits the surrounding design.
