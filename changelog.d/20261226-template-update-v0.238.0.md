### Changed

- Updated the build to project-template v0.238.0: `.github/workflows/code-review-pin.yml` loads the NCode Review
  release each pull request pins before it can merge, NCode Review's review step reads its settings from
  `NCODE_REVIEW_`-named variables and secrets, the landing check refuses a pull request whose `Release:` line
  disagrees with `version.json`, a plan can hold its pull request for a person's check, and the planning, review,
  shipping and run commands and skills tighten their rules.
