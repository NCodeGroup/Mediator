### Changed

- Updated the build to project-template v0.166.0: `.template/Publish-Release.ps1 -Notes` writes a release's notes from the changelog and `changelog.d/`, and, since merging makes no release here, `-Fold` writes the entry files in `changelog.d/` into the changelog's `[Unreleased]` section.
