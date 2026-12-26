### Changed

- Updated the build to project-template v0.238.0: `.github/workflows/code-review-pin.yml` adds a `Code review pin`
  check, which the merge gate requires once the template's baseline command has run for this repository; the landing
  check refuses a pull request whose `Release:` line disagrees with `version.json`, a plan can hold its pull request
  for a person's check, and the planning, review, shipping and run commands and skills tighten their rules.
