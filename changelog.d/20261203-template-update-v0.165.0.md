### Changed

- Updated the build to project-template v0.165.0: each plan writes its changelog entries to a file of its own in `changelog.d/`, so plans that run at the same time don't conflict on the changelog, CodeQL skips its jobs in a merge queue, and a push workflow that never ran on a merge commit stops the line.
