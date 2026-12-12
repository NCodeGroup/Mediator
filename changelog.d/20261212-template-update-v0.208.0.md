### Changed

- Updated the build to project-template v0.208.0: each Copilot skill longer than one read is split into a `SKILL.md`
  and parts in its own `references/` folder, `Get-PlanState.ps1` prints `protected-paths` and `/ship-plan` lists
  them in the pull request, `/ship-plan` takes the extra instruction `answered`, `/replan-step` and
  `/review-plan-diff` try a step that gives its text in a clone beside the main checkout, `/plan-issue` acts only on
  the comments of the run's own login or a collaborator, Claude Code has the commands `/plan-fable` and
  `/replan-fable`, which a person starts to plan on Fable, and the Best Practices map checks for `unsafe` code when
  it answers `dynamic_analysis_unsafe`.
