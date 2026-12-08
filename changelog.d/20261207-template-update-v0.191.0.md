### Changed

- Updated the build to project-template v0.191.0: `dotnet pack`, and with it the Definition of Done and CI, fails
  with `PT0205` on a packable project whose description is empty or the SDK's default, which both packages pass
  with their own `<Description>`, planning runs on Opus and every other workflow stage on Sonnet, as `AGENTS.md`
  says, runs watch their pull requests and fix what blocks them, and a follow-up only a person can do is filed with
  the `needs-person` label ([#55](https://github.com/NCodeGroup/Mediator/issues/55)).
