# Principles catalog

Ideas from Adam Wathan and Steve Schoger's *Refactoring UI*, paraphrased, each with the kind of variant it tends to produce. Use the bold heading, as written, for the principle line in a caption; a variant may name a second principle after it. Read the book for the full arguments; this file is only a prompt for variants.

Spread a run across the sections below. Ten variants drawn from one section usually look like the same card ten times.

## Hierarchy

**Emphasize by de-emphasizing**
When something competes with the main content, make it quieter instead of making the main content louder. Variant: shrink loud icons, put them on a soft tinted circle, lower their contrast.

**Balance weight and contrast**
Heavy elements such as solid icons and bold strokes look more prominent than text of the same color. Variant: give icons a lighter tone than the text next to them.

**Size isn't everything**
Weight and color separate primary from secondary better than big jumps in font size. Variant: title and description at nearly the same size, separated by weight and grey.

**Separate visual hierarchy from document hierarchy**
A heading does not have to look like a heading. Variant: turn the title into a small uppercase label and let the content or images lead.

**Labels are a last resort**
Data that explains itself does not need a "Label: value" pair. Variant: drop the labels and let format and context carry the meaning.

**Don't use grey text on colored backgrounds**
Grey on a tint looks washed out. Use a darker or lighter shade of the background's hue instead. Variant: a tinted band with text in the tint's deep shade.

## Layout and spacing

**Start with too much white space**
Begin generous, then remove space. Variant: a compact version with more air per element and fewer words.

**Use fewer borders**
Separate groups with spacing, a background change or a shadow instead of lines. Variant: sections divided by surface color.

**Start with a feature, not a layout**
Design the thing in the flow where it is used, not as a free-floating box. Variant: the component inside the screen that triggers it, collapsed to one line.

**Everything has an intended size**
Icons drawn for 16px look clumsy at 32px. Variant: put a small icon inside a sized shape instead of scaling it up.

## Color and depth

**Decorate your backgrounds**
A tinted band, subtle pattern or color change adds personality without new elements. Variant: a colored header strip carrying the title and an icon.

**Add color with accent borders**
A colored edge adds emphasis cheaply. Use with restraint; a rail on every rounded card looks templated.

**Use shadows to convey elevation**
Shadows say how close an element is to the user. Variant: a white surface with a soft shadow instead of a grey fill, for something that should feel lifted or interactive.

**Semantic colors need neighbors**
Red and green carry meaning, so pair them with a softer tint of the same hue for backgrounds, and keep them out of decorative use.

## Images

**Text needs consistent contrast**
Text over a photo must stay readable wherever it lands. Variant: put the text on a dark translucent pill or add an overlay.

**Use good photos (or none)**
A strong picture can do the explaining. Variant: show examples instead of describing them.

**Supercharge the defaults**
Replace generic bullets with icons, thumbnails or checkmarks that add information. Variant: a list where each row has a meaningful image or icon.

## Actions

**Semantics are secondary**
Style buttons by importance in the hierarchy, not by meaning. One solid primary, quiet secondary actions, and a destructive action that is only loud on the confirmation step. Variant: a confirmation step with one primary button and a text link.

**Don't overlook empty states**
The first thing a new user sees deserves design. Variant: the component before there is any content, with a clear first action.

## Finishing

**Supercharge with personality**
Font, radius and copy tone set the mood. Variant: the same content with a different voice, for example friendly copy instead of rules language.

**Limit your choices**
Pick from a fixed scale for size, space and color. Applies to every variant: reuse the template's sizes and tokens instead of inventing new ones per variant.
