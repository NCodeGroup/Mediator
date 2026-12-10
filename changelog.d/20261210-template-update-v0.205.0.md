### Changed

- Updated the build to project-template v0.205.0: a Copilot session whose subagent tool can't start the
  repository's custom agents runs each stage of the coordinating commands on a general-purpose subagent,
  `/ship-plan` waits for a release workflow run still going on the merge commit before it tags or publishes, the
  planning commands bring a plan branch up to the default branch before they read code, `/plan-issue` stops on an
  issue whose work already landed, `/address-feedback` answers a review bot's question without a change, and the
  Markdown link check skips a fenced block indented under a list item.
