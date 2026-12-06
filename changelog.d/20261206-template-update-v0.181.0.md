### Changed

- Updated the build to project-template v0.181.0: the Definition of Done checks the Markdown links as CI's
  Markdown checks job does when Node.js is on `PATH`, a template update's plan writes its changelog entries right
  before its gate, `build/Update-PublicApi.ps1` lists each removed symbol only under the project whose build
  reported it, and a merge recommendation waits for every check run on the pull request's head.
