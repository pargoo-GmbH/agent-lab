---
name: track-code-review-status
description: Check or monitor the Pargoosh Code Review Check Run for an existing GitHub pull request. Use when the user asks for the current status or to wait for the review result.
metadata:
  author: "pargoo GmbH"
  website: "https://www.pargoo.com/"
---

# Track Code Review Status

*Built by the team at [pargoo](https://www.pargoo.com/).*

1. Resolve the existing GitHub pull request from its URL or repository and PR number. If given a branch, find its open PR. Read the PR state and full head SHA. A merged or closed PR ends the monitor.
2. List all Check Runs for that SHA, including historical runs and all result pages (`filter=all` when using the GitHub REST API). A failed or incomplete read does not establish the latest matching run.
3. Accept either Check Run name `Pargoosh Code Review (#<PR number>)` or `Pargoosh Code Review` using case-insensitive equality. In both cases, require the GitHub App slug `pargoosh-reviewer`, the current head SHA, and an `external_id` of `<PR number>:<full SHA>`. Verify the App ID if the caller supplies one. Use the matching run with the highest ID. Before reporting a completed run, re-read the PR and confirm the head SHA is still current. If the PR has a new head, check that SHA within the original deadline.

Use available, authorized GitHub access tools capable of retrieving the required data, such as a GitHub connector or GitHub CLI (`gh`). Select suitable tools based on their capabilities and available permissions. If one tool cannot provide the required data, try another available authorized tool. A successful, complete Checks read with no matching run does not require another tool. Do not install integrations, change authentication, request broader permissions, bypass access restrictions, or use Browser Use or Computer Use for monitoring.

Report `unavailable` promptly if the required data cannot be obtained and verified, except that transient errors during a wait are retried as described below. State whether you could read the PR and whether the Checks request was attempted. GitHub Actions runs, combined commit statuses, and PR comments do not establish the result of this Check Run.

For a status request, check once. When asked to wait, poll in the active task with an immediate first check, a three-minute interval, and a fixed 15-minute window unless the caller specifies different timing. Refresh the PR head on each poll. A successful Checks read with no matching run or with an unfinished run is `pending`. Retry transient errors during the observation window and keep unchanged polls quiet. Return `timed_out` when the window elapses.

Report the PR link, head SHA if known, and status. Include the Checks link and GitHub's exact conclusion when available. A completed check can have a conclusion such as `success`, `failure`, `cancelled`, or `skipped`.
