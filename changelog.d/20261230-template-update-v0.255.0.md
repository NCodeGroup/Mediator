### Changed

- Updated the build to project-template v0.255.0: a Markdown check fails instruction files that fill an agent's
  context, the plan format opens with a checklist, every `*.lock.json` and `*.lock` file is a protected path, and
  `.githooks/commit-msg` refuses a commit whose first line isn't Conventional Commits, as the pull request titles in
  `AGENTS.md` and the commit messages in `CONTRIBUTING.md` now say.
