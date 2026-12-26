# UI Audit & Decision Guide

Use this reference to diagnose *the real website*, not to apply every suggestion indiscriminately.

## Turn observations into plans

| What you observe | What to examine | Concrete options |
| --- | --- | --- |
| Too many routes or two competing navigation systems | Are destinations redundant? Is a sidebar justified by nested content? | Combine related pages, clarify labels, move contextual links inside the relevant section, or remove the redundant nav |
| Every CTA has equal weight | What is the desired next action? | Give one action clearer prominence; quiet or relocate alternatives |
| Users may not realize the page continues | Is the next section clipped without a clue? | Reveal part of the next section, use a subtle scroll indicator or progression line |
| Text is lost over an image/video | Does contrast fail in different background states? | Reposition, add a soft localized gradient, adjust image brightness, change typography/contrast |
| Long paragraphs hide important points | What must be understood immediately vs on request? | Lead with the point, create meaningful subheadings, add an expandable deep dive, annotated image, or real diagram |
| Too many colorful chips and icons | Are they metadata, actions, or status? | Quiet the metadata, group it, and reserve color for genuine emphasis |
| Decorative graph with no real measurement | What does it help a reader decide? | Use sourced data or remove it; replace with a diagram if explaining a mechanism |
| A control appears clickable but is inert | Is it actually actionable? | Add a useful action or make it visually and semantically informational |
| Buttons feel unresponsive | Which states are absent? | Add hover, keyboard focus, pressed, pending, success/error, and disabled feedback as appropriate |
| Layout breaks on mobile | Is desktop structure being squeezed? | Reflow content, collapse nav, change order, improve touch targets and text wrapping |
| Too much animation | What is the signature effect and what competes? | Remove, slow, reduce, or make the effect user-invited |
| Key content sits behind extra clicks | Is each click worth its cost to the visitor? | Show the essential content by default, run a demo in place instead of adding a page before it, and keep expanders for optional depth |
| Copy serves the owner more than the visitor | Would a hurried first-time visitor understand it and care? | Lead with what the visitor gains; cut internal codes, jargon, and minor details |
| Inline cross-links everywhere | Do they blur where to go next, or look the same as inert tags? | Keep the few links that help, group the rest as related items, and style links differently from metadata |
| Every page has the same stack of panels | Does the layout suit what this page is for? | Choose a layout by purpose (see [layout ideas](microinteractions.md#vary-layouts-by-purpose)) |
| Empty bands around an image | Do the image and its frame have different proportions? | Match the frame to the image's aspect ratio, or crop with `object-fit: cover` when nothing important is lost |
| Near-identical buttons, headers, or footers | Are they separate copies that have drifted apart? | Consolidate them into one shared component with deliberate variants |

## Accessibility check: run tools, then inspect

Use **[WAVE](https://wave.webaim.org/)** (extension useful for local/authenticated pages), **[Lighthouse](https://developer.chrome.com/docs/lighthouse/)** in Chrome DevTools, or **axe-core** when available. Run checks on representative routes and states, not only the homepage. These are audits, not automatic proof of conformance.

Common findings worth handling:

- **Empty links / unlabeled icon controls:** Supply a meaningful accessible name or remove a nonfunctional link. Ensure icons alone still identify their purpose to assistive technology.
- **Very low contrast:** Adjust foreground, backdrop, or positioning. For WCAG AA, ordinary text typically requires **4.5:1** contrast; qualifying large text **3:1**. Also inspect focus indicators and non-text UI contrast where applicable. Test against changing imagery and motion.
- **Table column or row header alerts:** Data tables need correctly associated headers; don't mistake a layout grid for a data table. Check complex headers manually.
- **Redundant title attributes / link text alerts:** Inspect whether `title` duplicates visible text or the accessible name and creates noise. Not every alert is a defect; remove redundancy only when appropriate.
- **Missing labels, headings, alt text, document language:** Fix semantics and labeling, not only the visual appearance. Decorative images can have empty alt text when appropriate.
- **Form feedback:** Trigger invalid submissions, loading, success, network failure, and retry. Give clear messages and ensure important status changes are available to assistive technology.
- **Keyboard and modal flows:** Tab through everything. Check visible focus, logical order, Esc/close behavior, focus management, and return focus when dialogs close.

Useful documentation: [WAVE Help](https://wave.webaim.org/help), [WebAIM evaluation guide](https://webaim.org/articles/evaluationguide/), [WCAG 2.2](https://www.w3.org/TR/WCAG22/).

## Loading and page transitions

Test with an empty cache and a throttled connection, then click between pages. Many of these problems are invisible on a fast local preview.

- **Header or footer blinks between pages:** In a client-routed app, keep shared parts in a layout that stays mounted. On a multi-page site, render them in the initial HTML, keep their markup and size identical, and consider [cross-document view transitions](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API) where supported.
- **Text flashes in a fallback font:** Preload only the main font files and choose a `font-display` value deliberately. Match the fallback's metrics with `size-adjust` and `ascent-override` so any swap doesn't move the text.
- **A graphics scene appears layer by layer:** Show a still image first. Load textures, compile shaders, and render a complete frame out of sight, then fade the scene in. Keep the still image if loading fails, and never hold back text or navigation while waiting.
- **Content jumps:** Set image and video dimensions or `aspect-ratio`, and reserve space for late content. Active, hover, and pressed states shouldn't change an element's layout size; reserve the border or underline space, or animate with `transform`.
- **The wrong theme flashes:** Apply the saved or system theme before the first paint.

## Navigation and history

- **Back is reliable:** It returns to the same page and scroll position, with filters, tabs, and open panels restored where practical. Test it from deep in a long page.
- **No surprise navigation:** Labels or icons make it clear when a link opens a new tab, leaves the site, or starts a download. Include that information in the accessible name.
- **Content has an address:** Articles, detail views, and content modals have readable URLs that work when opened directly, refreshed, or shared. Back closes a routed modal and returns to the page beneath it.

## Responsive and performance review

- Check wide desktop, narrow laptop, tablet, mobile, zoomed text, and long translated or user-generated content.
- Check the page with touch and keyboard: hover-only reveals cannot hold necessary information.
- Test `prefers-reduced-motion`, slow hardware, and a failed/unsupported graphics context.
- On small screens, consider making content-heavy modals full-screen, with an obvious close control.
- Check every page in both light and dark mode if the site supports them.
- Watch for horizontal overflow, clipped controls, awkward line wraps, sticky headers covering anchors, and oversized blank areas.
- Confirm loading and scroll remain responsive. Prefer observing actual browser behavior over guessing from source code.

## Prioritize the roadmap

Classify findings as **fix** (broken, unreadable, inaccessible), **refine** (hierarchy, clarity, spacing), or **explore** (new experiences and effects). Recommend the highest-impact next phase first. Give each proposal a location, observed issue, intended change, and reason. Seek approval for meaningful redesigns; carry out routine scoped fixes without needless back-and-forth.
