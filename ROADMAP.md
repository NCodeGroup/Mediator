# Roadmap

What NCode.Mediator intends to do over the next year. Open issues hold the detail and the current state; this page
is the direction. It is reviewed at least once a year and when a release changes it.

## Scope

NCode.Mediator covers what [README.md](README.md) describes. A feature outside that starts as an issue, where the
maintainers say whether it fits.

## Next Twelve Months

- **Supported .NET.** Move both packages off the older LTS they target, past its end of support as of 2026-11-29, so
  they target only LTS releases Microsoft supports, and record which version ships the change
  ([#33](https://github.com/NCodeGroup/Mediator/issues/33),
  [ADR-0155](docs/decisions/project-template/0155-dotnet-code-targets-only-lts-releases-and-prose-names-no-dotnet-version.md)).
- **Publishing.** Publish the packages through nuget.org trusted publishing instead of an API key kept as a secret,
  retire the build and test jobs of `.github/workflows/main.yml`, which `ci.yml` already runs, and harden its publish
  job ([#25](https://github.com/NCodeGroup/Mediator/issues/25)).
- **Decisions left from the template upgrades.** Settle the assembly version, the auto-merge exception, the
  `CA1711` and `CA1716` names in the public API, who owns `Directory.Packages.props`, and the changelog's backfill of
  1.0.0 ([#25](https://github.com/NCodeGroup/Mediator/issues/25)).
- **Supply chain.** Keep external inputs pinned and current
  ([ADR-0008](docs/decisions/project-template/0008-external-inputs-are-pinned-and-kept-current.md)), drop NCode
  Review v1.7.0's cooldown exception once the version is three days old
  ([#32](https://github.com/NCodeGroup/Mediator/issues/32),
  [ADR-0009](docs/decisions/project-template/0009-new-dependency-versions-wait-a-cooldown.md)), and raise the OpenSSF
  Scorecard score where the repository controls it
  ([ADR-0020](docs/decisions/project-template/0020-github-projects-are-scored-by-openssf-scorecard.md)).
- **OpenSSF Best Practices.** Register the project at bestpractices.dev and reach the silver level, which needs a second
  owner for continuity ([GOVERNANCE.md](GOVERNANCE.md#continuity),
  [docs/best-practices-badge.md](docs/best-practices-badge.md)).

## Not Planned

No decision record or document rules out a feature yet. A request outside the [scope](#scope) starts as an issue; when
the maintainers rule one out, the decision is recorded in [docs/decisions/](docs/decisions/README.md) and listed here.
