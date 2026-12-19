# Changelog

All notable changes to the Tenet review GitHub Action. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[Semantic Versioning](https://semver.org/): while the major is `0`, a breaking change bumps the minor and says so here.

## [Unreleased]

## [v0.1.0] - 2026-12-19

First release, published as [`enspirit-labs/tenet-review`](https://github.com/enspirit-labs/tenet-review); use it as
`enspirit-labs/tenet-review@v0` (the `v0` tag follows the newest `v0.x`).

### Added

- One pull-request comment, edited in place, naming the personas and journey stages the changed
  files touch (from `tenet.json`).
- What is new on a touched stage since the branch began (inform-only).
- A Tenet review of the preview deploy, appended to the same comment.
- `fail-on` input (`high`, `medium` or `low`): fail the check when the preview review has a finding
  at or above that severity. Empty by default, which only reports. A value that is not a severity
  fails the run.
- `failed-rulebooks` output, and the `tenet.json` `fail.rulebooks` gate, unchanged.
- `prototype-id` / `workspace-id` inputs: report preview deploys to Tenet as waiting previews, and
  `/tenet version` comments.
