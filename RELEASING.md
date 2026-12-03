# Releasing

A release publishes `com.ringpublishing:gdpr:<version>` to GitHub Packages, tags the commit and creates the GitHub release.
It is done by the **Release** workflow, there is nothing to run locally.

## Steps

1. Open a release PR with three changes:
   - `sdk_version_name` (and `sdk_version_code`) in `gradle.properties`,
   - a new file `Changelogs/<version>` with the release notes,
   - the same notes at the top of `CHANGELOG.md`.
2. Merge it to `master`. The **CI** workflow runs on every PR and on `master`.
3. Go to **Actions → Release → Run workflow**, choose branch `master`.
   Tick **dry_run** the first time to check everything without publishing.
4. After the run, check that the version appears under **Packages** and in **Releases**.

## What the workflow does

1. Refuses to run outside `master` or when `Changelogs/<version>` or the `CHANGELOG.md` section is missing.
2. Stops when a release for that version already exists.
3. Runs unit tests and builds the release AAR.
4. Uploads the AAR, sources and POM to GitHub Packages (skipped if that version is already there).
5. Creates the tag `<version>` on the built commit and the GitHub release with `Changelogs/<version>` as the description.

If a run fails halfway, run it again: an already uploaded package and an existing tag on the same commit are skipped.

## Fastlane

The old `fastlane publish_open_source_sdk` lane still works, but it prepends `Changelogs/<version>` to `CHANGELOG.md` again
and pushes that commit to `master`. Use the workflow instead.
