---
name: ui-iterations
description: Turn one UI component (a screenshot, code or a description) into a single HTML page that shows the original next to design iterations, each captioned with the Refactoring UI principle behind it. Use when asked for iterations, variations, alternatives or redesigns of a component, card, sheet, form or screen.
---

# UI iterations

Produce one self-contained HTML page: the original component on top, then N redesigns below it (default 10). Each redesign changes one idea and says which idea in its caption, so the page reads as a set of design decisions rather than a mood board.

## Inputs

- **The component**: a screenshot, its code, or a description. If the request is for a later round ("10 more on V05"), the chosen variant becomes the new original.
- **N**: the number of iterations, 10 if not given.
- **Constraints** the user states, for example "must fit our design system" or "keep the copy". Treat these as hard rules for every variant.

## 1. Understand the original

- If you can read the product's code, rebuild the original from its real styles: colors, spacing, radii, shadows and type come from the theme or token files, not from eyeballing the screenshot. Note which tokens it uses.
- Look for a pattern the product already has for the same job (another menu, empty state, permission screen). An existing pattern is the strongest variant and often the first fix.
- Write down what is weak about the original. That note becomes the V00 caption and steers the variants.

## 2. Plan the variants

- Pick ideas from `references/principles.md`. Spread them across hierarchy, layout and spacing, color and depth, images, actions and context, so no two variants are the same card with a new color.
- One idea per variant. If one fix is a prerequisite for the rest (for example, moving to the product's own surface token), make it the first variant, keep it in every later one, and say so in the page intro.
- Order variants from the smallest change to the largest.
- Keep the component's copy, meaning and visual language. Prefer copy that already exists in the product. Mark any copy you invent as an example in that variant's note.

## 3. Build the page

- Start from `assets/template.html`. Set its tokens to the product's values, with a dark theme if the product has one.
- V00 is the original, recreated faithfully. Variants are V01, V02 and so on.
- Each figure gets a caption: tag, short name, principle line, and a two to three sentence note on what changed and why. Name the tokens or components a variant uses, so an engineer can build it.
- Scope each variant's CSS under its own class and keep every color on a token. Reuse the template's scales instead of inventing sizes per variant.
- Show the component at its real width and in its real context when that matters (a sheet over a screen, a row in a list). Make interactive parts work: toggles, inputs, open and close.
- For pictures, use the CSS recipes in `references/placeholder-images.md`. Never hotlink images.

## 4. Check before delivering

- Render the page and look at it in light and dark themes. Fix overlaps, clipped text, missing icons and anything that only works in one theme.
- Re-read every caption against its variant: the note must describe what is on screen.

## 5. Deliver

- Publish the page as an artifact if your environment has an artifact or preview tool; otherwise write the HTML file and give its path.
- Reply with the link or path, a table of tag, change and principle, your recommendation (one or two variants and why), and what the user must replace: invented copy, placeholder images, stand-in icons.

See `examples/order-shipped.html` for a finished run.
