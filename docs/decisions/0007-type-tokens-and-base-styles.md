# 7. Ship type tokens, and a required base stylesheet that uses them

- Status: proposed
- Date: 2026-12-17

## Context and Problem Statement

The font slice added Hind and `--cl-font-family`. Sizes, weights, line heights and the space around headings were still set separately on each site. On the library website they were uneven: `h3` was lighter than `h4`, `h5` and `h6` were smaller than body text, and about 15 other text sizes were one-offs.

Tokens only hold values. Each site still has to write the rules, like `h1 { font-size: var(--cl-font-size-h1); }`, that put them on the page. When the design system adds or changes a rule, every site has to notice and copy it, and sites drift apart.

## Decision Drivers

- Library sites should have the same type without each developer rebuilding it.
- The sites use different frameworks: Bootstrap on Springshare, Semantic UI on InvenioRDM, none on some. Shared rules mustn't fight them.
- Values change in one place.
- Headings on phones should fit without a site writing media queries.
- Users' browser font size and zoom must keep working.

## Considered Options

1. Tokens only. Each site writes its own rules.
2. Tokens, plus a required stylesheet of plain element rules.
3. Tokens, plus an optional stylesheet of element rules with zero specificity.
4. Tokens, plus a required stylesheet of element rules with zero specificity.

## Decision Outcome

**Chosen: Option 4.**

### Option 1: tokens only — rejected

Safe, since a variable does nothing until a site uses it. But each site rewrites the same rules, and a new rule, like space above headings, reaches no one until each developer adds it.

### Option 2: required plain element rules — rejected

Every site gets the same type, but plain `h1 { }` rules clash with framework styles, and a site would need `!important` to beat them.

### Option 3: optional `base.css` with zero specificity — rejected

Safe for every framework, but every public-facing library site must install the design system so they share one brand identity. An optional file lets sites skip the type and drift apart, which is the problem this decision solves.

### Option 4: required `base.css` with zero specificity — chosen

`base.css` styles `body`, `h1`–`h6`, `p`, `small`, `b` and `strong` with the tokens. Every site loads it. Every selector is wrapped in `:where()`, which has zero specificity, so any rule a site or framework writes wins without `!important`. Where a site styles an element, `base.css` does nothing to it. Where nothing does, the element gets the library's type.

### The values

- **Sizes are in rem,** so they follow the user's browser font size.
- **`h1` and `h2` are fluid:** `clamp()` scales `h1` from 30px to 38px and `h2` from 24px to 30px with the screen width. `h3`–`h6` are fixed.
- **No heading is smaller than body text:** `h4` 20px, `h5` 18px, `h6` 16px.
- **`--cl-font-size-large`** (18px) is for larger text that isn't a heading, like intro text, so it doesn't borrow a heading token.
- **`--cl-font-size-small`** (14px) is the one size for captions, dates and metadata.
- **Three weights:** 400 normal, 600 headings, 700 bold. Hind 300 and 500 are no longer built, which saves two downloads.
- **Line height:** 1.75 for body text, 1.2 for headings.
- **Spacing:** `--cl-space-sm` 8px, `--cl-space-md` 16px, `--cl-space-lg` 24px. Space above a heading separates it from the content before it: 24px above `h2`, 8px above `h3`–`h6`. Space below ties it to its content: 16px below `h1`–`h3`, 8px below `h4`–`h6`. Paragraphs have 16px below.

## Consequences

Good:

- One file gives a site the library's type.
- A rule added to `base.css` reaches every site, on that site's release track.
- No site has to override the base styles with `!important`.

Bad, and accepted:

- **Sites with unstyled pages will change** when they first load `base.css`: their headings and spacing start to match the library's. Owners check their staging sites before the release.
- **Zero specificity means framework styles win too.** On Springshare, Bootstrap's heading weight and the Look & Feel fonts beat `base.css`, so libguine keeps its own stronger rules that use the same tokens. Semantic UI needs its own settings, as INSTALL.md shows.
- **Spacing tokens cover only type for now.** Padding and other spacing will be added in a later slice.
- **Text still set to weight 300 or 500 shows at 400,** the nearest weight Hind ships, until the site moves it to 400 or 600.
