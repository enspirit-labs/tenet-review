# Tenet review (GitHub Action)

> Published as [`enspirit-labs/tenet-review`](https://github.com/enspirit-labs/tenet-review) on the GitHub Marketplace. Releases:
> [CHANGELOG.md](CHANGELOG.md).

A GitHub Action for repos with a `tenet.json` ([its schema](https://github.com/enspirit-labs/tenet-review/blob/main/tenet-manifest.v1.json)),
the same file the [`tenet` CLI](https://www.npmjs.com/package/tenet-cli) reads. On a pull request it:

1. Reads the repo's `tenet.json`.
2. Gets the PR's changed files (via the GitHub API — no checkout required for this part).
3. Intersects them against `tenet.json`'s `routes[].match` / `components[].match` globs.
4. Posts **one** PR comment summarizing which personas/stages the changed files touch —
   editing that same comment in place on every later push, never posting a new one.
5. If a preview URL is available (an input, or read off the PR's deployment statuses),
   runs `tenet review <url>` and appends the findings to the same comment, grouped by
   rule, worst severity first.

This is **not governance** — it's living context for your team and your agents, the same
line the CLI's own README draws. **Informational by default**: the check always exits 0
unless your own `tenet.json` opts a rulebook into `fail`, or your workflow sets `fail-on` (see below), and even then the
failure message says exactly which rulebook you opted in and why.

**Not in this slice**: persona walkthroughs against the preview deploy. That's a
separate, later, opt-in feature ("pre-flight, not user research") — this Action never
drives a synthetic persona through your app.

## Setup

1. Mint a **`ci`-scoped** personal access token — Tenet → Account → Personal access
   tokens → New token → scope `ci`. Never use a `full`-scope token here: `ci` is
   read-only across personas/journeys/rulebooks/the design brief, plus exactly the two
   writes this Action's underlying CLI calls need
   (`/api/scan/url`, `/api/manifest/validate`) — see the CLI README's "The `ci` scope"
   section for the full list.
2. Add it as a repository secret: **Settings → Secrets and variables → Actions → New
   repository secret**, named `TENET_CI_TOKEN` (any name works — see the workflow below,
   which is what actually maps it to `TENET_TOKEN` in the job's environment).
3. Add a workflow calling this Action on `pull_request` (example below).

### Example workflow

```yaml
# .github/workflows/tenet-review.yml
name: Tenet review

on:
  pull_request:

permissions:
  contents: read
  pull-requests: write # to post/update the summary comment

# Cancels a still-running check when the same PR is pushed to again. Also closes the small
# race where two runs of this Action on the same PR, close enough together that neither has
# posted its comment yet, could both create one.
concurrency:
  group: tenet-review-${{ github.workflow }}-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  tenet-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4 # so this Action can read tenet.json

      - uses: enspirit-labs/tenet-review@v0
        env:
          TENET_TOKEN: ${{ secrets.TENET_CI_TOKEN }}
        with:
          # Omit tenet-api-url to use https://tenet.enspirit.us (the default).
          tenet-api-url: https://tenet.enspirit.us
          # Omit preview-url to let the Action read it off this PR's deployment
          # statuses (what Vercel/Netlify/Amplify publish automatically). Set it
          # explicitly if your host doesn't, or if you already have the URL as a
          # prior step's output:
          # preview-url: ${{ steps.deploy.outputs.preview-url }}
```

`actions/checkout` is required before this step — the Action reads `tenet.json` off the
local checkout rather than over the network, the same file every other Tenet tool in
this repo reads.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `tenet-api-url` | no | `https://tenet.enspirit.us` | Your Tenet deployment. |
| `preview-url` | no | _(read from PR deployment statuses)_ | A live URL to run `tenet review` against. |
| `fail-on` | no | _(empty: report only)_ | Fail the check when the preview review has a finding at or above this severity: `high`, `medium` or `low`. `medium` fails on `medium` and `high`. A value that is not one of these fails the run, so a typo can not quietly switch the gate off. Separate from the `fail` rulebooks below, which keep working. |
| `prototype-id` | no | | The Tenet prototype these previews belong to. With it set, each preview deploy is reported as a waiting preview (never a version) and a `/tenet version` pull-request comment keeps the newest preview as a version. See `docs/git-previews.md`. |
| `workspace-id` | no | `tenet.json` `workspace` | The workspace, for `/tenet version`. |
| `github-token` | no | `${{ github.token }}` | Used only to list the PR's changed files and post/edit the comment — never sent to Tenet. |

The `ci` token may also report a waiting preview (`POST /api/prototypes/{id}/waiting`) and register a version from a `/tenet version` comment (`POST /api/prototypes/register`). Nothing else changes.

## Environment

| Variable | Required for | Notes |
|---|---|---|
| `TENET_TOKEN` | enrichment (persona/stage names, rule counts) and the preview review | A **`ci`-scoped** personal access token. Without it, the comment still posts with raw manifest ids and no preview review runs — this Action degrades rather than fails. |
| `TENET_API_URL` | same as above | Alternative to the `tenet-api-url` input; the input wins if both are set. |

## Outputs

| Output | Description |
|---|---|
| `comment-url` | URL of the comment this run posted or updated. |
| `failed-rulebooks` | Comma-separated ids of the `tenet.json` `fail` rulebooks that had findings on the preview (empty when the run passed, including when there was no preview to check). |

## What is new on a touched stage

When a changed file matches a `tenet.json` route that names a `persona` and a `stage`, the
comment adds one section: what has landed on that journey stage since the branch began.

```
### New on the stages this PR touches

- **Manage plan** — since 24 Sep: 1 recorded walk (stalled here), 1 pin, 1 record; 1 persona walkthrough (pre-flight, not user research; stalled here); 1 record contradicts persona claim “prefers weekly digests” (unconfirmed).
  - Change plan (recorded walk · stalled · 28 Sep) — [Open in Tenet](…)
  - Plan interview (record · DRAFT (unconfirmed) · contradicts “prefers weekly digests” (unconfirmed) · 30 Sep) — [Open in Tenet](…)
  - Priya (persona walkthrough — pre-flight, not user research · stalled · 29 Sep) — [Open in Tenet](…)
```

Wording follows the evidence house style: kinds are named directly with counts first (no
umbrella noun), synthetic kinds follow a semicolon and are labeled in words, on the stage
line and again on each item. The year is added to a date only when it is not the current one.

- "Since" is the committer date of the merge-base of the PR head and its base, read from
  GitHub's compare endpoint (so a shallow checkout does not matter).
- The data is `GET /api/journeys/{id}/stages/{stage}/recent-evidence`, readable by
  the `ci`-scoped token. Each item is a label and a link to Tenet, never source text.
- Persona walkthroughs, agents' pins and scan findings are labeled "pre-flight, not user
  research" and are never counted as records.
- **Silent when nothing changed**: no section, not a "nothing new" line.
- **Inform-only**: it never affects the exit code. If the endpoint errors, answers 403 (a token
  minted before this endpoint joined the `ci` scope) or the branch start cannot be read, the
  section is left out and a warning is logged.

## The `fail` gate and `fail-on`

There are two gates, and either one may fail the check. Both are opt-in, and when both fire the
failure message names both.

**`fail-on` (this workflow's choice, by severity).** Set it in the workflow:

```yaml
      - uses: enspirit-labs/tenet-review@v0
        with:
          fail-on: high   # high | medium | low; leave out to only report
```

The preview review's findings carry a severity each (`high`, `medium`, `low`, the same names
`tenet review --fail-on` takes). If any is at or above `fail-on`, the check fails with:

> This check is failing because this workflow set `fail-on: high` and the preview review found 1
> finding in 4 places at or above high severity. Fix the findings above, or raise the threshold, to
> make this pass.

The comment says either way what `fail-on` found. With no preview URL there is nothing to judge, so
`fail-on` does nothing.

**`tenet.json` `fail` (the repo's choice, by rulebook).**

By default, nothing here can turn a check red — every finding is informational. A repo
opts a rulebook into blocking its own build by listing it in `tenet.json`:

```json
{
  "workspace": "…",
  "routes": [],
  "fail": { "rulebooks": ["<rulebook-id>"] }
}
```

Only when the **preview review finds something against one of those specific
rulebooks** does this check fail — and the message always says so explicitly, e.g.:

> This check is failing because this repo set `WCAG 2.1 AA: fail` (3 findings) in
> tenet.json's "fail" block. Every other finding in this review is informational only.

It never fails because Tenet is unreachable, because a rulebook id is stale, or because
some *other*, non-opted-in rulebook found something (`fail-on` aside, which judges every rulebook) — those cases are reported (in the
comment, or a build warning) and the check still passes.

## Exit codes

A GitHub Action has two outcomes, not an exit-code range: the step passes (`0`) or fails (`1`).
They line up with the CLI's codes like this:

| Step result | When |
|---|---|
| passes (`0`) | Findings of any severity with no `fail-on` and no `fail` rulebook hit; `fail-on` set and everything is below it; no preview URL; Tenet unreachable or rate-limited (reported in the comment as "not a pass", never as a failure); no `tenet.json`. |
| fails (`1`) | A finding is at or above `fail-on` (the CLI's exit `2`); a `tenet.json` `fail` rulebook has findings; the `fail-on` input is not `high`, `medium` or `low`; or the Action itself errored. |

The CLI's exit `1` (could not run) is deliberately **not** a failure here: this Action never turns
a Tenet outage into a red build. Use `tenet review --fail-on` in a plain `run:` step if you want
that stricter behavior.

## Source

This repository holds the published build. The source, tests and build steps live with Tenet;
see `DEVELOPING.md` there.
