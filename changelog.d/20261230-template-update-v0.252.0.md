### Changed

- Updated the build to project-template v0.252.0: merges that wait for the tag workflow each keep their run, the
  landing check refuses a release another landing pull request names, `.template/watch-pull-requests.mjs` wakes a run
  for a failed check or the last one, `.template/Test-NestedCalls.ps1` names anonymous objects in another call's
  arguments, and the planning, review, shipping and run commands and skills tighten their rules.

### Fixed

- Copilot CLI sessions in this repository no longer stop with "Static system messages and tool definitions exceed the
  model's usable context budget": each agent tool loads `AGENTS.md` and the template's rules once, Claude Code through
  `.claude/rules/agents.md`, and `.github/copilot/settings.json` sets `contextTier` to `long_context`.
