# Installing the design system

The design system is hosted at `https://media.library.caltech.edu/design-system/`.
It is installed on a site by adding a `<link>` and a `<script>` tag.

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

A key site on `/v1.0/` gets fixes automatically. It gets new features when its owner changes the URL to `/v1.1/`.

## Adding it to a site

Put these in the page `<head>`. Change the folder to match your track.

### Key sites

```html
<link rel="stylesheet" href="https://media.library.caltech.edu/design-system/v1.0/tokens.css">
<script type="module" src="https://media.library.caltech.edu/design-system/v1.0/design-system.js"></script>
```

### Internal and low-risk sites

```html
<link rel="stylesheet" href="https://media.library.caltech.edu/design-system/tokens.css">
<script type="module" src="https://media.library.caltech.edu/design-system/design-system.js"></script>
```

### Staging and test sites

```html
<link rel="stylesheet" href="https://media.library.caltech.edu/design-system/dev/tokens.css">
<script type="module" src="https://media.library.caltech.edu/design-system/dev/design-system.js"></script>
```

### Files in each folder

| File | What it is |
|---|---|
| `tokens.css` | Colors as CSS variables: brand palette and `--cl-` role tokens |
| `design-system.js` | All web components in one file |
| `footer-global.js` | Just `<footer-global>` |
| `footer-global-lite.js` | Just `<footer-global-lite>` |
| `card-layout.js` | Just `<card-layout>` |
| `version.js` | The version number, release date and commit |

Load `design-system.js`, or only the component files the site uses. Not both.

## Testing on dev

Every change is checked on `/dev/` before it is released.

### Staging sites

Staging sites load `/dev/`, so they get every merge to main. Check them after each merge.

### Library website

The library website has no staging site. It has a test mode that loads `/dev/`.

Turn test mode on in your browser:

```
https://library.caltech.edu/library/home?test=on
```

- Use this exact URL. `www.library.caltech.edu/?test=on` redirects and drops `?test=on`.
- Test mode loads `/dev/`, plus the test versions of the site's own CSS and JS.
- A red TESTING banner shows at the top of every page.
- It stays on in that browser until you turn it off. Patrons never see it.

Turn test mode off:

```
https://library.caltech.edu/library/home?test=off
```

Test mode is per site. Turn it on separately for LibGuides and LibCal.

## Which release to cut

| Release | Example | When | Uploads to |
|---|---|---|---|
| Patch | `1.0.0` → `1.0.1` | Fixes or updates something that already exists | `/design-system/` and `/v1.0/` |
| Minor | `1.0.1` → `1.1.0` | Adds a new web component | `/design-system/` and a new `/v1.1/` |
| Major | `1.1.0` → `2.0.0` | A redesign. Not expected | `/design-system/` and a new `/v2.0/` |

Rules:

- Release only after the change passes on `/dev/`.
- A release must never require HTML changes. Existing tags and attributes keep working. New features are opt-in, for example a new attribute.

## Cutting a release

### 1. Merge and test on dev

1. Develop on a branch, open a PR, and merge it into main.
2. The change uploads to `/dev/` automatically.
3. Ask the team to check their staging sites, and check the library website in test mode.
4. If something breaks, fix it and merge again. Repeat until it passes.

### 2. Create the draft (dry run first)

Website: **Actions** → **Release** → **Run workflow** → choose the bump → leave **Dry Run** checked → **Run workflow**.

CLI:

```
gh workflow run release.yml --repo caltechlibrary/design-system --ref main -f bump=patch -f dry_run=true
```

Checks the build without changing anything. Use `bump=minor` or `bump=major` as needed.

If it passes, run it for real:

Website: same as above, with **Dry Run** unchecked.

CLI:

```
gh workflow run release.yml --repo caltechlibrary/design-system --ref main -f bump=patch -f dry_run=false
```

Bumps the version, commits it, tags it and creates a draft release.

### 3. Write notes and publish

Website: **Releases** → the new draft → **Edit** → write the notes above the generated commit list → **Publish release**.

Publishing starts the **Publish to S3** workflow, which uploads the files.

Check it finished:

```
gh run list --repo caltechlibrary/design-system --workflow publish-to-s3.yml --limit 1
```

### 4. Confirm the files are live

```
curl -s https://media.library.caltech.edu/design-system/version.js | grep version
```

The latest folder should show the new version.

Check the minor folder too. For `1.0.1`:

```
curl -s https://media.library.caltech.edu/design-system/v1.0/version.js | grep version
```

### 5. After a minor or major release

Tell key site owners the new folder is ready, for example `/v1.1/`.

## Moving a key site to a new minor version

1. Change the folder in the site's `<link>` and `<script>` tags. For example, `/v1.0/` → `/v1.1/`.
2. Check the site.

## Old minor folders

Old minor folders are removed once a month, after checking that no key site still loads them.
