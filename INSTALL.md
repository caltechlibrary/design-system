# Installing the design system

The design system is hosted at `https://media.library.caltech.edu/design-system/`.
It is installed on a site by adding a `<link>` and a `<script>` tag.

This guide is for developers adding the design system to a site. To release a new version, see [RELEASING.md](RELEASING.md).

## Which folder to add

There are three folders. Pick the one for your kind of site.

| Folder | Holds | Use it on | Gets updates |
|---|---|---|---|
| `/design-system/dev/` | Unreleased: whatever is on main | Staging and test sites | On every merge to main |
| `/design-system/` | The latest release | Internal and low-risk sites: dataset, datatools, pairtree | On every release |
| `/design-system/v1.0/` | The latest patch of one minor version | Key sites: library website, CaltechAUTHORS, CaltechDATA, Oral Histories | Every patch, automatically. A new minor needs a URL change |

How a pinned folder changes over time:

| Release | `/v1.0/` | `/v1.1/` |
|---|---|---|
| `1.0.0` | Created with `1.0.0` | |
| `1.0.1` (patch) | Updated to `1.0.1` | |
| `1.1.0` (minor) | Stays at `1.0.1` | Created with `1.1.0` |
| `1.1.1` (patch) | Stays at `1.0.1` | Updated to `1.1.1` |

A key site on `/v1.0/` gets fixes automatically. It gets new web components when its owner changes the URL to `/v1.1/`.

Updates never require HTML changes. Existing tags and attributes keep working, and new features are opt-in, for example a new attribute.

## Adding it to a site

Put these in the page `<head>`. Change the folder to match your track.

### Key sites

```html
<link rel="stylesheet" href="https://media.library.caltech.edu/design-system/v1.0/tokens.css">
<link rel="stylesheet" href="https://media.library.caltech.edu/design-system/v1.0/fonts.css">
<link rel="stylesheet" href="https://media.library.caltech.edu/design-system/v1.0/base.css">
<script type="module" src="https://media.library.caltech.edu/design-system/v1.0/design-system.js"></script>
```

### Internal and low-risk sites

```html
<link rel="stylesheet" href="https://media.library.caltech.edu/design-system/tokens.css">
<link rel="stylesheet" href="https://media.library.caltech.edu/design-system/fonts.css">
<link rel="stylesheet" href="https://media.library.caltech.edu/design-system/base.css">
<script type="module" src="https://media.library.caltech.edu/design-system/design-system.js"></script>
```

### Staging and test sites

```html
<link rel="stylesheet" href="https://media.library.caltech.edu/design-system/dev/tokens.css">
<link rel="stylesheet" href="https://media.library.caltech.edu/design-system/dev/fonts.css">
<link rel="stylesheet" href="https://media.library.caltech.edu/design-system/dev/base.css">
<script type="module" src="https://media.library.caltech.edu/design-system/dev/design-system.js"></script>
```

### Files in each folder

| File | What it is |
|---|---|
| `tokens.css` | Colors as CSS variables: brand palette and `--cl-` role tokens |
| `fonts.css` | The Hind font, self-hosted. Use it with `var(--cl-font-family)` |
| `base.css` | Body text, headings and paragraphs set with the tokens. See [Base styles](#base-styles) |
| `fonts/` | The font files and their license, `OFL.txt`. `fonts.css` loads them |
| `design-system.js` | All web components in one file |
| `footer-global.js` | Just `<footer-global>` |
| `footer-global-lite.js` | Just `<footer-global-lite>` |
| `card-layout.js` | Just `<card-layout>` |
| `version.js` | The version number, release date and commit |

Load `design-system.js`, or only the component files the site uses. Not both.

## Base styles

`base.css` sets the font, size, weight, line height, color and spacing of body text, headings `h1`–`h6`, paragraphs, `small` and `strong`. Every site loads it, so type matches across the library's sites with no CSS of your own.

Every rule in it has zero specificity, so any rule your site or framework writes wins. Frameworks that style their own classes, like Semantic UI's `.ui.header`, need the same values set in their own settings. Use the tokens:

```css
.ui.header {
  font-family: var(--cl-font-family);
  font-weight: var(--cl-font-weight-heading);
}
```

## Checking your staging site

Staging sites load `/dev/`, so they get every change before it is released.
Before a release, the design system maintainers will ask you to check your staging site.

The library website has no staging site. It checks `/dev/` with its own test mode.

## Moving a key site to a new minor version

When a new minor version is announced, for example `/v1.1/`:

1. Change the folder in the site's `<link>` and `<script>` tags. For example, `/v1.0/` → `/v1.1/`.
2. Check the site.
