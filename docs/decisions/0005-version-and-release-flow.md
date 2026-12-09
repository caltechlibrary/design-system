# 5. Release through three tracks: dev, latest, and pinned minor versions

- Status: proposed
- Date: 2026-10-15
- Updated: 2026-12-08

## Context and Problem Statement

This doc outlines a simple way to release design system updates to production sites. Right now the design system has no versioning, so every change goes straight to every site with no testing.

Three considerations were addressed:

Consideration 1: We need a testing process so changes get checked before they reach key public-facing sites. We also don't want to hand-update 14 sites every time we make a change.

Consideration 2: The design system isn't one file. It's a group of related files (components, tokens, fonts, logos) that have to be versioned together.

Consideration 3: We want to build on the release workflow Tommy already created instead of starting from scratch.

## Decision Drivers

- Changes should be checked before they reach public-facing sites.
- Updating a site's URL is manual work, and there are about 14 sites. Most
  releases should need no URL changes at all.
- Key sites should get tested fixes without a URL change.
- The release process should build on the existing Release and Publish to S3
  workflows rather than replace them.
- A version's files have to stay together.

## Considered Options

1. No versions: every site loads the latest release
2. Every site pins an exact version
3. Pre-releases: staging sites pin a beta, key sites pin a minor version
4. Frozen minor versions: every change is a patch to the latest folder, and key
   sites pin minor folders that never change
5. Three tracks: dev, latest, and pinned minor folders that get patches

## Decision Outcome

**Chosen: Option 5.**

### Option 1: no versions — rejected

This is how CL-web-components works today. Nothing can be tested on a real
site before it reaches every site, and no site can wait.

### Option 2: exact pinning everywhere — rejected

The most control, and the most work. Every patch would mean manually editing about 14 sites' URLs.

### Option 3: pre-releases — rejected

Proposed first, and workable. Minor and major changes would go out as betas
(`1.5.0-beta.1`) to their own folder, and staging sites would pin to them. It
needs pre-release support in `tools/bump-version.js` and `release.yml`, two
more choices in the Release workflow, and a URL change on every staging site
for every beta. Option 5 gets the same protection for key sites with none of
that.

### Option 4: frozen minor versions — rejected

Testing would happen on the latest folder, so every change would need a patch
release before anyone could check it. Key sites would not get fixes until the
next minor release and a URL change. It also turns patch and minor around:
patches would carry new features, and minors would only mean "tested."

### Option 5: three tracks — chosen

Each track is a folder.

| Folder | Holds | Used on | Gets updates |
|---|---|---|---|
| `/design-system/dev/` | Unreleased: whatever is on main | Staging and test sites, the library website's test mode | On every merge to main. No release needed |
| `/design-system/` | The latest release | Internal and low-risk sites, e.g. dataset, datatools, pairtree | On every release |
| `/design-system/v1.5/` | The latest patch of one minor version | Key sites: CaltechAUTHORS, CaltechDATA, Oral Histories, library website | On patch releases of that minor. A new minor needs a URL change |

What each release type means:

- A **patch** (`1.5.0` → `1.5.1`) fixes or updates something that already
  exists. It updates the pinned minor folder, so key sites get it
  automatically.
- A **minor** (`1.5.1` → `1.6.0`) adds a new web component. It
  creates a new minor folder, and key sites move to it when they're ready.
- A **major** (`1.6.0` → `2.0.0`) follows the same steps as a minor. None is
  expected unless there is a redesign.

How a change reaches sites:

1. Merge to main. It uploads to `/dev/` automatically.
2. The team checks it on staging sites, and on the library website with test
   mode on.
3. If something breaks, fix it and merge again. Repeat until it passes.
4. Run the Release workflow, choose the bump, and publish the draft release.
5. A patch uploads to `/design-system/` and the current minor folder
   (`/v1.5/`). Latest and key sites get it.
6. A minor or major uploads to `/design-system/` and a new folder (`/v1.6/`).
   Latest sites get it. Key site owners are told the new URL and update when
   ready.

Versions are folders, not file names (`/v1.6/design-system.js`, not
`/design-system-1.6.js`), so all of a version's files stay together and the
files can find each other by relative path.

## Consequences

Good:

- Everything is checked on `/dev/` before it is released.
- Key sites get tested fixes automatically, with no URL change.
- Key sites only take new features when their owners update a URL.
- Most releases need no URL changes.
- `tools/bump-version.js` and `release.yml` need no changes. Patch, Minor and
  Major already exist.

Bad, and accepted:

- **Patches change key sites without their owners doing anything.** They are
  checked on `/dev/` first, and a bad patch can be fixed with another patch.
- **New releases must never require HTML changes.** New features are opt-in,
  for example a new attribute, and existing markup always keeps working. This
  is what lets patches reach key sites safely. The tag names and attributes
  are final as of 1.0.0.
- **The library website has no staging site.** Its test mode loads `/dev/`
  instead: visiting any page with `?test=on` turns it on in that browser, and
  `?test=off` turns it off. Patrons never see it.
- **Old minor folders accumulate.** They are cleaned up monthly, after
  checking that no key site still loads them.

## More Information

- `publish-to-s3.yml` needs these changes:
  - On every merge to main, upload to `/dev/`.
  - On a release, upload to `/design-system/` and to the minor folder for that
    version (`1.6.1` → `/v1.6/`). For a patch that folder already exists; for
    a minor or major it is new.
- The first release will be `1.0.0`, made by choosing Major from `0.0.0`. It
  comes once libguine is fully converted to the design system foundation.
  Until then, all work is checked on `/dev/` and nothing is released.
- This ADR matches the Confluence page "Release Workflow for Design System".
