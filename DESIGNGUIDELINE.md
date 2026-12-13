# Design Guideline

This document describes the visual design of the Open Process Management website and how to apply it when adding or changing pages. All styles live in one shared stylesheet: `css/style.css`.

## Principles

1. **Quiet and readable.** The site is mostly read, not clicked. White space, clear typography and calm surfaces come first.
2. **Grayscale by default.** The whole site uses white and a fine scale of grays. There are no brand colors for decoration.
3. **Colour carries meaning.** Colour appears only in callouts (blue = info, green = tip), in the soft blue primary button and in the yellow highlighter marker. Because nothing else is coloured, these stand out immediately.
4. **Hairlines, not heavy borders.** Structure comes from 1px lines and light gray surfaces, not from thick rules or strong backgrounds.
5. **Content before technology.** The design should never compete with the text. If in doubt, leave it out.

The style is inspired by modern documentation sites such as [docs.continue.dev](https://docs.continue.dev/).

## Colour

All colours are defined as CSS custom properties in `:root` in `css/style.css`. Always use the variables, never hard-coded values.

| Variable        | Value     | Use |
|-----------------|-----------|-----|
| `--paper`       | `#FFFFFF` | Page background |
| `--surface`     | `#FFFFFF` | Cards, table rows, diagram shapes |
| `--subtle`      | `#FAFAFA` | Quiet areas: footer, table header, example boxes, hover |
| `--tint`        | `#F4F4F5` | Slightly stronger highlight, nav hover |
| `--line`        | `#E4E4E7` | Default 1px borders and dividers |
| `--line-strong` | `#D4D4D8` | Hover borders, secondary diagram strokes |
| `--ink`         | `#18181B` | Headings, strong text, primary button |
| `--ink-soft`    | `#3F3F46` | Body text |
| `--muted`       | `#71717A` | Secondary text: lead, bylines, captions, nav |
| `--accent`      | `#52525B` | Legacy name, mid gray |
| `--accent-dark` | `#18181B` | Legacy name, focus outline |

`--accent` and `--accent-dark` were blue in an earlier version. They are kept as gray aliases so existing markup keeps working. Do not reintroduce colour through them.

### Accent colours: soft blue, green and yellow

These are the only colours on the site. They are also defined in `:root`.

| Variable          | Value     | Use |
|-------------------|-----------|-----|
| `--info-bg`       | `#EFF6FF` | Info callout and primary button background |
| `--info-bg-hover` | `#DBEAFE` | Primary button hover |
| `--info-line`     | `#BFDBFE` | Light blue line (reserve) |
| `--info-border`   | `#60A5FA` | Info callout left border, button hover border |
| `--info-icon`     | `#3B82F6` | Info callout icon |
| `--info-text`     | `#1E40AF` | Dark blue text (reserve) |
| `--tip-bg`        | `#F0FDF4` | Tip callout background |
| `--tip-border`    | `#4ADE80` | Tip callout left border |
| `--tip-icon`      | `#22C55E` | Tip callout icon |
| `--signal`        | `#FACC15` | Highlighter marker (`.highlight`) and the logo dot |

Blue means "this matters / start here" and stands for **open software** (principles 1–3: Source, Standards, Interfaces). Green means "practical tip" and stands for **open processes** (principles 4–5: Data, Participation). Yellow is a highlighter for one or two key words in a headline (e.g. "you." in the hero). Use them only in these roles.

## Typography

- **Font:** `Inter` if installed, otherwise the system UI font (`system-ui`, Segoe UI, Roboto, Helvetica Neue, Arial). No web fonts are loaded.
- **Body:** 1.0625rem (17px), line height 1.7, colour `--ink-soft`.
- **Headings:** weight 700 (h3: 600), tight letter spacing (−0.025em), colour `--ink`.
  - Hero `h1`: up to 4.25rem
  - Article `h1`: up to 3.5rem
  - `h2`: up to 2.25rem (articles: 1.75rem)
  - `h3`: about 1.1rem
- **Secondary text** (lead, standfirst, bylines, captions) uses `--muted`.
- **Small labels** (table headers, "Check", example titles) are uppercase, 0.72–0.75rem, weight 600, letter spacing 0.04–0.06em.
- Keep paragraphs readable: `max-width: 38em` on the home page, 46rem column in articles.

## Layout and spacing

- **Content width:** `--wrap: 72rem`, side padding `--gutter: clamp(1.25rem, 4vw, 3rem)`.
- **Sections** (`section.block`) are separated by a 1px `--line` and have generous vertical padding (3.5–6rem).
- **Radius:** `--radius: 12px` for cards, tables and boxes; 8px for small elements; pill shape (`999px`) for buttons.
- **Breakpoints:** 44rem (mobile table), 52rem (multi-column), 60rem (hero), 64rem (article TOC).

## Components

### Header
Sticky, white with slight transparency and blur, 1px bottom line. The logo is drawn with `currentColor`; the right dot is filled with the yellow `--signal` (class `logo-dot`). Nav links are muted and get a gray pill background on hover.

### Eyebrow
`.eyebrow` is a small uppercase label above a headline, with a yellow dot that echoes the logo. On the home page it names the initiative ("Open Process Management") above the hero headline. Use it once per page at most.

### Buttons
- `.button.button-primary`: soft blue background (`--info-bg`), dark gray border and text (`--ink-soft`); on hover a slightly stronger blue. Use once per view for the main action. It should invite, not shout.
- `.button.button-secondary`: white with 1px border.

### Cards
Used for principles (`.principles`), articles (`.article`), the project table (`.directory`) and "Get involved" (`.involve`). They have a white background, a 1px `--line` border and 12px radius. On hover the border turns `--line-strong` and the background may turn `--subtle`. A placeholder card (`.article-empty`) uses a dashed border.

### Callouts
Use callouts for content that must stand out. The icon is added by CSS, so the markup is just a class:

```html
<p class="callout callout-info">A key statement the reader should remember.</p>

<div class="callout callout-tip">
  <p>A practical tip, e.g. how to check this in your own project.</p>
</div>
```

- **Info (blue):** key statements and important facts. In articles, the central rule of each section uses `class="callout callout-info rule"` (slightly larger text).
- **Tip (green):** practical advice the reader can apply right away.
- Use at most one coloured callout per section. Do not use callouts on the home page.
- Do not invent new callout colours. If something is neither info nor tip, use an example box or plain text.

### Principle groups
The five principles belong together, so they always stay in **one** list (`.principles`), never split into separate cards. The group is shown by a 4px coloured left border on each row:

- `.principle.p-software` (blue): Open Source, Open Standards, Open Interfaces
- `.principle.p-process` (green): Open Data, Open Participation

The check cell (`.check`) is tinted with the group colour (`--info-bg` / `--tip-bg`) and fills the whole cell: a full-height column on desktop, a band at the bottom of each row on mobile.

A small legend above the list (`.principle-legend` with `.lg-software` / `.lg-process`) names the two groups and the question each one answers.

The numbering runs from 01 to 05 without a break. The project table repeats the grouping in a header row (`.group-row` with `.g-software` / `.g-process`), with a hairline (`.g-start`) between the groups.

### Example boxes
`.example` is a neutral gray box (`--subtle`, 1px border) for case studies and illustrations. Its `h3` is a small uppercase label.

### Tables
`.directory` is a bordered card with a light gray header row. Status marks: `.mark` (empty circle, not fulfilled), `.mark-partial` (half filled), `.mark-yes` (filled black), `.mark-na` (short gray dash, not applicable). Libraries and tools often do not touch the process principles; use `.mark-na` there, never an empty circle. Under each project name, `.kind` names the type of project (e.g. Workflow engine, Library, Tool).

### Article pages
- `.back` link with arrow, `h1`, `.byline`, `.standfirst` (muted lead), all inside `.article-head`.
- `.article-layout` puts a sticky table of contents (`.toc`) next to the text on wide screens.
- `.principles-overview` is a bordered list for summaries.
- `.note` ends the article with a muted remark above a hairline.

### Footer
Light gray (`--subtle`) with a 1px top line and muted links.

## Diagrams

Diagrams are inline SVG and styled by CSS classes, never by hard-coded colours.

- Shapes are white with `--line-strong` strokes. Flows use `--muted`.
- The one element that carries the message (e.g. the "open" task, the key box) is emphasised with an `--ink` stroke: `.task-open`, `.fig-box-key`.
- Labels use the sans font, 14px, weight 600, `--ink`. Small text uses 12px `--muted`.
- Keep animation to a single, purposeful moment and respect `prefers-reduced-motion`.

## Do and don't

**Do**
- Use the CSS variables for every colour.
- Use 1px borders and gray surfaces to group content.
- Use blue and green only for callouts and the primary button, yellow only for `.highlight`, the logo dot and the eyebrow dot.
- Check new pages on a narrow screen (below 44rem).

**Don't**
- Add brand colours, gradients or shadows.
- Use solid, saturated button backgrounds (e.g. black or strong blue).
- Use thick borders or coloured section backgrounds.
- Put more than one coloured callout in a section.
- Use `.highlight` more than once per page, or on whole sentences.
- Add inline `style` attributes or hard-coded colours in HTML or SVG.

## Dark mode

There is no dark mode on purpose. The audience mostly reads articles, and the fine gray scale works best on white. Because all colours are variables, a `prefers-color-scheme: dark` block could be added later if the community asks for it.
