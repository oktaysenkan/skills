# Skills

Agent skills for designing and refining UI. They work with any agent that reads `SKILL.md` files, including Claude Code, Codex and opencode.

## ui-iterations

Give it one component, as a screenshot, code or a description, and it returns a single HTML page: the original on top and ten redesigns below it. Each redesign changes one thing and is captioned with the idea behind it, taken from *Refactoring UI*, so you can see why it might be better and pick by principle rather than by taste.

[Open the full example](skills/ui-iterations/examples/order-shipped.html)

What you get:

- **The original, rebuilt faithfully**, with a note on what is weak about it.
- **Ten variants, smallest change first**: hierarchy, spacing, color and depth, images, actions and context, so the set covers different ideas instead of ten recolors.
- **A caption per variant**: short name, principle, and what changed. Invented copy and placeholder images are flagged.
- **Your design system kept**: when the agent can read your code, it rebuilds the original from your real tokens and names the tokens each variant uses.
- **Light and dark themes** and working interactions (toggles, inputs, open and close).
- **A recommendation** of the one or two variants worth building.

### Usage

```text
/ui-iterations
[screenshot of the component]
Must fit our design system.
```

Other prompts that trigger it:

- "Give me 10 iterations of this settings card."
- "Show alternatives for the empty state in `src/components/Inbox`."
- "Five variations of V04, keep the copy."

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add oktaysenkan/ui-iteration
```

In Claude Code, as a plugin:

```text
/plugin marketplace add oktaysenkan/ui-iteration
/plugin install ui-iteration@oktaysenkan
```

In opencode, the repo's `opencode.json` already points at `./skills`.

From a local checkout, run `npx skills add .` in the repo root.

## Repository layout

```text
skills/ui-iterations/
├── SKILL.md                      what the agent follows
├── references/principles.md      the Refactoring UI ideas, as prompts for variants
├── references/placeholder-images.md   CSS "photos" so pages never hotlink images
├── assets/template.html          the page the agent starts from
└── examples/order-shipped.html   a finished run
```

## Credit

`ui-iterations` draws on [*Refactoring UI*](https://www.refactoringui.com) by Adam Wathan and Steve Schoger. The principles catalog paraphrases the book as prompts for variants; it is not a substitute for reading it.

## License

[MIT](LICENSE)
