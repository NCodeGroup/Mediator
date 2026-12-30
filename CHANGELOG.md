# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- `AssemblyVersion` now moves only with the major version (for example `1.0.0.0` for every 1.x release), so a minor or patch upgrade keeps the same assembly identity. `FileVersion` and `InformationalVersion` keep the exact version. Previously `AssemblyVersion` was the full package version.
- The public API is tracked in `PublicAPI.Shipped.txt`; it is unchanged from 1.0.0.
- Updated the build to project-template v0.61.2: analyzer settings, workflows and agent instructions.
- Updated the build to project-template v0.145.1: the repository's contribution policy is curated, so issues and discussion are welcome and code is by invitation ([#26](https://github.com/NCodeGroup/Mediator/issues/26)).
- Package versions come from version.json through Nerdbank.GitVersioning, and each pack is validated against the published 1.0.0 packages ([#26](https://github.com/NCodeGroup/Mediator/issues/26)).
- Each package carries its own readme on nuget.org ([#26](https://github.com/NCodeGroup/Mediator/issues/26)).
- `GOVERNANCE.md` names the maintainer and the owners, `ROADMAP.md` lists the plans for the next twelve months, and `docs/assurance-case.md` states the security requirements, the threat model, the design principles and the weaknesses it counters ([#35](https://github.com/NCodeGroup/Mediator/issues/35)).
- Updated the build to project-template v0.153.0: every pull request runs a dependency review and a check of the Markdown links, CI fails on a gap in the README layout, and a dev container sets up the tools in a GitHub Codespace or VS Code.
- Each package's readme opens with the package's name and its CI, target framework and license badges, and the README's project links follow the template's list.
- The NCode Review workflow no longer carries ADR-0009's cooldown exception for NCode Review v1.7.0, which is now past the three-day cooldown ([#32](https://github.com/NCodeGroup/Mediator/issues/32)).
- Updated the build to project-template v0.154.1: a template update ends with the command that brings the repository's GitHub settings up to the template version, the Markdown link check leaves out vendored copies under a `vendor/` folder, and the README's project list links the changelog ([#41](https://github.com/NCodeGroup/Mediator/issues/41)).
- Updated the build to project-template v0.154.5: template updates running at once on one PC no longer fail on Copier's shared cache, the update's trial run prints the notes the update prints for this repository, and a pull request whose first review has no finding gets its merge recommendation.
- Updated the build to project-template v0.156.0: `/run-epic` runs an epic in this repository to Done one pass at a time, merge recommendations open with `Autopilot: ready to merge at <commit>.`, and a template update's plan and pull request judge every open follow-up issue the update may complete.
- Updated the build to project-template v0.158.0: Stop the Line leaves Dependabot's update jobs out of the runs it checks, a template update takes a change to a project-owned file that an earlier update deferred, `/run-epic` runs an epic in another repository, and merging a release's pull request starts `publish-image.yml` where a project builds a container image, which this repository doesn't.
- Updated the build to project-template v0.162.0: auto-merge of an NCode Review pin bump is turned on only where the default branch's rules require a status check, a Claude Code cloud session runs the repository's Git hooks, a release's version carries no prerelease label, and a push workflow that never ran on a merge commit stops the line.
- Updated the build to project-template v0.165.0: each plan writes its changelog entries to a file of its own in `changelog.d/`, so plans that run at the same time don't conflict on the changelog, CodeQL skips its jobs in a merge queue, and a push workflow that never ran on a merge commit stops the line.
- Updated the build to project-template v0.166.0: `.template/Publish-Release.ps1 -Notes` writes a release's notes from the changelog and `changelog.d/`, and, since merging makes no release here, `-Fold` writes the entry files in `changelog.d/` into the changelog's `[Unreleased]` section.
- Updated the build to project-template v0.167.1: `/run-epic` asks once whether to run one pass or run on
  autopilot, and a pull request that a renumber or merge step merged the default branch into lands with a merge
  commit or a squash, never by rebasing.
- Updated the build to project-template v0.173.0: Claude Code keeps no auto memory and a lesson goes into an
  issue, planning commands stop on a story a `/run-epic` run holds, reports hand work over as one command or
  decision, and the template's .NET setup, support and baseline scripts need PowerShell 7.6 or later, which
  `CONTRIBUTING.md` and `AGENTS.md` name.
- Updated the build to project-template v0.175.0: every command and prompt files the problems and lessons of its
  run as issues, sending problems with the template's own files to `NCodeGroup/project-template` as the new
  `template-feedback` line in `AGENTS.md` says, a plan's follow-up that changes another repository is filed there, a
  template update's pull request lists each template version it takes, and `/run-epic` skips a story another session
  has already planned.
- Updated the build to project-template v0.181.0: the Definition of Done checks the Markdown links as CI's
  Markdown checks job does when Node.js is on `PATH`, a template update's plan writes its changelog entries right
  before its gate, `build/Update-PublicApi.ps1` lists each removed symbol only under the project whose build
  reported it, and a merge recommendation waits for every check run on the pull request's head.
- Updated the build to project-template v0.191.0: `dotnet pack`, and with it the Definition of Done and CI, fails
  with `PT0205` on a packable project whose description is empty or the SDK's default, which both packages pass
  with their own `<Description>`, planning runs on Opus and every other workflow stage on Sonnet, as `AGENTS.md`
  says, runs watch their pull requests and fix what blocks them, and a follow-up only a person can do is filed with
  the `needs-person` label ([#55](https://github.com/NCodeGroup/Mediator/issues/55)).
- Updated the build to project-template v0.203.0: NCode Review v1.8.0 reviews each pull request, a template
  update's plan records each open issue it completes, runs re-run each failed check once before judging it and
  name the protected paths and re-planned steps in a pull request's description, and the merge gate counts a
  merge queue that merges one pull request at a time in place of the up-to-date requirement.
- The `build` and `test` checks of `.github/workflows/main.yml` also run in a merge queue, so a queue that
  requires them can merge, while its `publish` job still runs only on a release
  ([NCodeGroup/project-template#1141](https://github.com/NCodeGroup/project-template/issues/1141)).
- Updated the build to project-template v0.205.0: a Copilot session whose subagent tool can't start the
  repository's custom agents runs each stage of the coordinating commands on a general-purpose subagent,
  `/ship-plan` waits for a release workflow run still going on the merge commit before it tags or publishes, the
  planning commands bring a plan branch up to the default branch before they read code, `/plan-issue` stops on an
  issue whose work already landed, `/address-feedback` answers a review bot's question without a change, and the
  Markdown link check skips a fenced block indented under a list item.
- Updated the build to project-template v0.208.0: each Copilot skill longer than one read is split into a `SKILL.md`
  and parts in its own `references/` folder, `Get-PlanState.ps1` prints `protected-paths` and `/ship-plan` lists
  them in the pull request, `/ship-plan` takes the extra instruction `answered`, `/replan-step` and
  `/review-plan-diff` try a step that gives its text in a clone beside the main checkout, `/plan-issue` acts only on
  the comments of the run's own login or a collaborator, Claude Code has the commands `/plan-fable` and
  `/replan-fable`, which a person starts to plan on Fable, and the Best Practices map checks for `unsafe` code when
  it answers `dynamic_analysis_unsafe`.
- Updated the build to project-template v0.212.0: the Definition of Done checks a library's README layout and takes
  `-SkipCoverage`, `.template/Test-NestedCalls.ps1` names a call nested in another call's arguments, the planning,
  review, shipping and run commands and skills tighten their rules, `Get-PlanState.ps1` can print only the protected
  paths a branch changes, and a pull request whose plan names the failed runs it fixes is recommended while the
  default branch's line is stopped
  ([#64](https://github.com/NCodeGroup/Mediator/issues/64)).
- Updated the build to project-template v0.213.1: the Definition of Done is the only check of a library's README
  layout, a package's release notes link the changelog and the `changelog.d` entries that exist,
  `build/Update-PublicApi.ps1` reports by its exit code what needs a hand edit, an issue that waits on an event no
  issue tracks opens with a `Waits on` callout, and the planning, review, shipping and run commands and skills
  tighten their rules.
- Updated the build to project-template v0.227.0: `.template/check-default-branch.mjs` checks the default
  branch for Stop the Line, `.template/apply-plan-step.mjs` applies a plan's step in the planning dry run,
  the Markdown check fails a list item that only links a decision record, the state script prints
  `in-pre-release:` for the line it computes, an outside plan lands through a draft pull request in its
  target repository, the dev container's Dockerfile comment names its own Ubuntu release, and the planning,
  review, shipping and run commands and skills tighten their rules.
- Updated the build to project-template v0.234.0: a pull request's description lists the issues its plan
  leaves open, `/run-feedback` and `/address-feedback` read every page of a pull request's review threads and
  comments, `/ship-plan` rewrites a stale list of protected paths, a plan checks .NET tests that can skip from
  their TRX results, `.template/Publish-Release.ps1` reads the repository again after a passing GitHub fault,
  NCode Review v1.9.0 reviews each pull request, the API compatibility page says how a local pack proves the
  baseline, and the planning, review, shipping and run commands and skills tighten their rules.
- Updated the build to project-template v0.238.0: `.github/workflows/code-review-pin.yml` adds a `Code review pin`
  check, which the merge gate requires once the template's baseline command has run for this repository; the landing
  check refuses a pull request whose `Release:` line disagrees with `version.json`, a plan can hold its pull request
  for a person's check, and the planning, review, shipping and run commands and skills tighten their rules.
- Updated the build to project-template v0.245.0: the commands, skills and prompts that plan, execute, review, ship and
  watch a pull request tighten their rules, Claude Code commands longer than one read are split into
  `.claude/command-parts/`, `.template/watch-pull-requests.mjs` has the run commands wait on pull requests without
  model turns, `.github/copilot/settings.json` starts Copilot CLI on the Sonnet model with no co-author trailer, and
  `build/dod.ps1` takes `-Serial`.

## [1.0.0] - 2026-01-19

Initial release.

[Unreleased]: https://github.com/NCodeGroup/Mediator/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/NCodeGroup/Mediator/releases/tag/v1.0.0
