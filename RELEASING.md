# Releasing the design system

This guide is for developers maintaining the design system. To add the design system to a site, see [INSTALL.md](INSTALL.md).

Why it works this way: [ADR 0005](docs/decisions/0005-version-and-release-flow.md).

## Where things upload

| Event | Uploads to |
|---|---|
| Merge to main | `/design-system/dev/` |
| Patch release | `/design-system/` and the current minor folder, e.g. `/v1.0/` |
| Minor or major release | `/design-system/` and a new minor folder, e.g. `/v1.1/` |

## Which release to cut

| Release | Example | When |
|---|---|---|
| Patch | `1.0.0` → `1.0.1` | Fixes or updates something that already exists |
| Minor | `1.0.1` → `1.1.0` | Adds a new web component |
| Major | `1.1.0` → `2.0.0` | A redesign. Not expected |

Rules:

- Release only after the change passes on `/dev/`.
- A release must never require HTML changes. Existing tags and attributes keep working. New features are opt-in, for example a new attribute.
- Patches reach key sites automatically, so they get the same testing as anything else.

## Cutting a release

### 1. Merge and test on dev

1. Develop on a branch, open a PR, and merge it into main.
2. The change uploads to `/dev/` automatically.

   Check it finished:

   ```
   gh run list --repo caltechlibrary/design-system --workflow publish-to-s3.yml --limit 1
   ```

3. Ask the team to check their staging sites.
4. Check the library website in test mode:

   ```
   https://library.caltech.edu/library/home?test=on
   ```

   Test mode loads `/dev/`. See libguine's `docs/deploy-steps.md` for how it works.

5. If something breaks, fix it and merge again. Repeat until it passes.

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

Tell key site owners the new folder is ready, for example `/v1.1/`. Point them to "Moving a key site to a new minor version" in [INSTALL.md](INSTALL.md).

## Old minor folders

Old minor folders are removed once a month, after checking that no key site still loads them.
