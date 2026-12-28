### Changed

- Updated the build to project-template v0.245.0: the commands, skills and prompts that plan, execute, review, ship and
  watch a pull request tighten their rules, Claude Code commands longer than one read are split into
  `.claude/command-parts/`, `.template/watch-pull-requests.mjs` has the run commands wait on pull requests without
  model turns, `.github/copilot/settings.json` starts Copilot CLI on the Sonnet model with no co-author trailer, and
  `build/dod.ps1` takes `-Serial`.
