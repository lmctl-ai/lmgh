# lmgh examples

LMScript recipes compiled against the lmgh schema and run by the `lmgh`
host. Each example defaults to `octo/demo` and can be pointed at any
repository with arguments; runs use the ambient `gh` authentication.

| File | What it does | gh access | Arguments |
|---|---|---|---|
| [repo-overview.lms](repo-overview.lms) | Repository metadata: branch, license, stars, topics, last push | read | `<owner> <repo>` |
| [open-prs.lms](open-prs.lms) | Lists open PRs with author and branch, drafts flagged | read | `<owner> <repo>` |
| [issue-digest.lms](issue-digest.lms) | Groups open issues by first label into a JSON report | read | `<owner> <repo>` |
| [pr-triage.lms](pr-triage.lms) | Checks/reviews/mergeability digest for one PR | read | `<owner> <repo> <number>` |
| [failing-workflows.lms](failing-workflows.lms) | Failing workflow runs; exits 4 (`APP_FAIL`) when any exist | read | `<owner> <repo>` |
| [release-notes.lms](release-notes.lms) | Recent releases with tag, name and date | read | `<owner> <repo>` |
| [search-repos.lms](search-repos.lms) | Repository search with stars and descriptions | read | `<query>` |
| [create-issue.lms](create-issue.lms) | Creates an issue; dry-run unless a 5th argument is given | write | `<owner> <repo> <title> [body] [--dry]` |
| [submit-pr.lms](submit-pr.lms) | Human-in-the-loop PR: writes a review TOML for the operator, submits only on approval | write | `<owner> <repo> <title> [head] [--dry]` |
| [ci-errors.lms](ci-errors.lms) | WHY recent runs failed: first recognized error per failed job, linked JSON findings | read | `<owner> <repo> [run-limit=5]` |
| [org-ci-health.lms](org-ci-health.lms) | Table of latest observed default-branch runs per workflow across repositories | read | `<owner> <repo[,repo...]>` |
| [stale-prs.lms](stale-prs.lms) | PRs inactive for N days, including draft/conflict findings | read | `<owner> <repo> [days=30]` |
| [unreviewed-prs.lms](unreviewed-prs.lms) | Open PRs with no approving reviews or approved decision | read | `<owner> <repo>` |
| [release-readiness.lms](release-readiness.lms) | Latest stable release and latest observed default-branch CI per workflow | read | `<owner> <repo>` |
| [issue-triage-unlabeled.lms](issue-triage-unlabeled.lms) | Open issues needing labels | read | `<owner> <repo>` |
| [repo-audit.lms](repo-audit.lms) | Missing license, description and topics across an owner's repositories | read | `<owner> [repo]` |
| [review-pr.lms](review-pr.lms) | Human-in-the-loop PR review: writes a verdict TOML (`APPROVE`/`REQUEST_CHANGES`/`COMMENT`), submits only on approval | write | `<owner> <repo> <number> [event] [--dry]` |
| [pr-merge-blockers.lms](pr-merge-blockers.lms) | Every open PR that cannot merge yet, with reasons (failing checks, requested changes, conflicts, draft); exits 4 when any | read | `<owner> <repo>` |
| [search-work.lms](search-work.lms) | One user's open PRs and assigned issues across repositories | read | `<user>` |
| [merge-if-green.lms](merge-if-green.lms) | Merges a PR only when triage is clean, otherwise reports why and exits 4; dry-run unless `--live` | write | `<owner> <repo> <number> [merge\|squash\|rebase] [--live]` |
| [close-issue.lms](close-issue.lms) | Closes an issue with a reason; dry-run unless `--live` | write | `<owner> <repo> <number> [reason] [--live]` |
| [comment-pr.lms](comment-pr.lms) | Posts a PR comment; dry-run unless `--live` | write | `<owner> <repo> <number> <body> [--live]` |
| [add-label.lms](add-label.lms) | Adds a label to an issue or PR; dry-run unless `--live` | write | `<owner> <repo> <number> <label> [--live]` |
| [create-release.lms](create-release.lms) | Creates a draft release from an existing tag; dry-run unless `--live` | write | `<owner> <repo> <tag> [title] [--live]` |
| [pr-status.lms](pr-status.lms) | Batch triage for a list of PRs: one line per PR plus a READY N/M summary | read | `<owner/repo#number> [owner/repo#number ...]` |

## Running

Each recipe is a complete script: it builds an `_lmcode_` program against the
lmgh host and executes it with `run_lmcode`. Nothing to compile separately:

```sh
lmscript examples/open-prs.lms lmctl-ai lmgh     # gh auth as usual
```

`lmgh` must be discoverable (on `PATH`, or installed with
`lmscript install github:lmctl-ai/lmgh`). Runtime requirement: `gh` >= 2.45.0
with its own auth.

`./test.sh` runs every example against the canned `gh` double in
[tests/fake-gh.py](../tests/fake-gh.py), and diffs stdout and report files
against [tests/expected/](../tests/expected/).

## Task recipes

Arguments are `<owner> <repo> [extra]`, defaulting to `octo/demo`; `repo-audit`
defaults to all repositories returned by `user:octo` (or restrict it with a
repository argument).

```sh
mkdir -p build
lmscript examples/ci-errors.lms lmctl-ai lmgcp 5
lmscript examples/org-ci-health.lms lmctl-ai lmgh,lmgcp
lmscript examples/stale-prs.lms octo demo 30
```

Each recipe writes `build/NAME.txt` or `.json` before `report.fail_if_any()`;
the script then exits with the host outcome: exit 0 means no findings, exit 4 means findings, and exit 3 means an incomplete
scan due to a host/API/log error. `ci-errors` includes historical failed runs
within its requested window; a newer green run does not erase earlier failures.
Log matching is heuristic, so jobs without recognized errors link back to their
full logs. Empty/deleted/inaccessible logs fail honestly; log retrieval has no implicit output ceiling or host deadline. Error lines and reports may contain
repository data, so inspect before sharing.

Search/list scans are bounded (100 PRs/issues/repos/runs; 30 releases); results
are the latest **observed** runs, not a guarantee that all required workflows ran
on the latest commit. `release-readiness` is a review aid, not permission to
release. `stale-prs` computes its inactivity cutoff when the script starts. Org CI accepts a comma-separated repository list, not an unbounded org scan.

`./test.sh` covers every recipe with 14 offline scenarios, pinned stdout AND
report bytes, including a clean release, missing CI, missing logs, multiple
repositories, stale/conflicting drafts, and metadata gaps. Goldens are never
regenerated by the test run.
