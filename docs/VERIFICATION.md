# Live verification status

## Deployment guidance — v0.14.5 (2026-12-31)

Explain how to inject the master password at launch and protect process environments, legacy files and backups. Recommend trusted certificates and verified TLS for remote connections.

Documentation review only. The examples describe deployment choices. They do not change defaults, enforce access controls or establish new live verification. Runtime and governance code are unchanged.

References include [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html).

## Response integrity — v0.14.4 (2026-12-29)

Reject empty, null or undecodable JSON reads with an explicit API error. Keep legitimate empty write acknowledgements. Route malformed nonempty write responses through the existing uncertain-outcome path. Keep job trace and log responses as text, including legitimate empty logs.

Local regressions in `tests/test_response_integrity.py` exercise HTTPX response decoding with a mock transport. No new live deployment verification is claimed. These checks cover the tested paths and do not validate every upstream response schema.

References include [HTTP 204 semantics](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.5), [JSON syntax](https://www.rfc-editor.org/rfc/rfc8259.html#section-2), [GitLab job trace](https://docs.gitlab.com/api/jobs/#retrieve-a-log-file-for-a-job). The decision to require data for a JSON read is a client contract.

This document records what has and has not been validated against real CI
servers, so the maturity claim is auditable rather than a vibe.

## Already live-verified ✅ — Gitea 1.27.0 (2026-07-20)

- `doctor` against a live server: version detected, **token scope probe** confirmed
  the credential actually authenticates (`authenticated as 'aiops'`).
- Reads cross-checked against Gitea's own API: `overview`, `projects` (repo count
  matched `/api/v1/repos/search` exactly, with the truncation envelope present),
  `pipelines list`, `artifacts list`.
- RCA: `rca pipelines`, `rca stale`, `rca storage` all ran against the live server.
- **Platform registry behaves as designed**: GitLab-only resources fail fast on
  Gitea with a message naming every resource the platform *does* expose, rather
  than silently returning nothing.

**A real bug was found and fixed by this run**: that fail-fast message was being
reported by the CLI as `Error: Missing required key or environment variable: "..."`.
The correct explanation was inside the quotes, but the headline sent the reader
hunting a config/env problem that did not exist. Unsupported resources now raise a
dedicated `UnsupportedResource` (a `KeyError` subclass, so existing handlers keep
working) and the CLI reports it as what it is. `proxy-aiops` already had this
pattern right — this repo had diverged from it.

## Not yet live-verified ⚠️

- ~~**GitLab** — the entire GitLab platform branch, which is the richer of the two~~
  **Closed 2026-08-03 against a real GitLab CE 19.2.1 with a registered runner.
  No defects found.** Recorded because a clean result is evidence too:
  - `doctor` reported the version, the authenticated identity, and a token-scope
    probe; `overview` and `runners list` matched the server, with the truncation
    envelope and the `runnersSupported` note intact.
  - **A pipeline that genuinely failed** — a shell-executor runner registered to
    the project, a job running `exit 7`, GitLab recording
    `failure_reason: script_failure`. `rca pipelines` classified both failed
    pipelines and, importantly, reported the *evidence* it used.
  - **Governed writes closed the loop**: `runners pause` → the server reports
    `paused: true` → `undo apply` → `resume_runner`, `effectVerified: true` →
    the server reports `paused: false`. `pipelines retry` re-ran the job (which
    failed again, correctly) and recorded **no** undo, which is right — a retry
    has no inverse.

> **One thing examined and deliberately left alone.** With no trace marker, a
> job in a stage named `test` is classified `test-failure` from the stage name
> even though GitLab supplied `failure_reason: script_failure`. That looks like
> the server's own attribution losing to a name guess — but on GitLab a real
> test failure *also* reports `script_failure` (the script exits non-zero
> either way), so the field does not discriminate and the stage name is genuine
> extra signal. The classifier records `evidence: job/stage name contains
> 'test'`, so the basis is auditable. Changing this would make the common case
> worse; it is not a defect.
- ~~**Actual pipeline runs**~~ — **closed 2026-08-03 on the GitLab side**: a
  registered runner executed a job that really failed, so the RCA classified
  real failures rather than an empty list. The **Gitea** side still has no
  runner attached.
- ~~**Guarded writes on GitLab**~~ — **all closed 2026-08-10 against a live
  GitLab 19.2.1** (`runners pause/resume` with undo and `pipelines retry` were
  already closed on 2026-08-03).
  - `pipelines cancel`: exercised on a **pending** pipeline and on a genuinely
    **running** one (`priorState.status: "running"`). The dry-run changed
    nothing; the real call moved exactly the named pipeline to `canceled` and
    left the other alone.
  - `artifacts delete`: exercised on both branches, and they behave differently
    in a way the tool had not accounted for.
    - The **bulk** path (`older_than_days = 0`) is asynchronous: GitLab answers
      **202 Accepted** and removes only what it deems eligible. It reported a
      completed, irreversible destruction of 7 artifacts / 13,673 bytes and
      audited `ok`, while **100 seconds later all seven were still on the
      server**. Now returns `outcomeUnknown`, reports `inventoryAtRequest` as an
      upper bound, and exits 2.
    - The **per-job** path is synchronous and genuinely works — the archives
      really disappeared. It over-counted, though: a job's `job.log`
      (`file_type: "trace"`) is listed as an artifact but survives that
      endpoint, so three files were claimed destroyed that were not. Traces are
      now excluded and `fileType` is exposed on every row.
    - The dry-run's `currentCount` had always been `null` (it read a `total` key
      the listing envelope does not define), so the blast radius of a HIGH-risk
      irreversible delete was never stated. Fixed and verified: it now reports 7.
  - That run also showed artifact sizes rendering as floats on the **read** path
    — the earlier round fixed only the write path, and this document implied the
    whole surface was done. It was not; it is now.

## Still open

- **The `search_limit`-style scale questions**: the lab project had a handful of
  jobs, so nothing here exercises pagination of a large artifact inventory.
- **Gitea artifacts** remain unexercisable: `upload-artifact@v3` reports success
  but the artifact API stays empty, and `@v4` fails outright on act_runner
  v0.6.1 — a platform limitation, not a tool defect.

## Gitea — live-verified 2026-08-10 (Gitea 1.24.7 + act_runner v0.6.1)

A real repository, a registered runner, and a workflow whose jobs genuinely
ran: `build` succeeded and `failing-test` exited 7. `doctor` reported the
version and authenticated identity; `overview` and `projects` matched the
server. **Three defects, two of them serious:**

- 🔴 **The whole pipeline surface had never worked on Gitea.** `pipelines`,
  `pipeline` and `pipeline_jobs` were mapped to `/api/v1/repos/{p}/actions/runs`
  and its children — **paths that do not exist**. Confirmed against the
  server's own `swagger.v1.json`: the only `/actions/runs/...` path is
  `/{run}/artifacts`, and the real listing is `/actions/tasks`, whose rows are
  individual **jobs** sharing a `run_number` (despite the payload naming them
  `workflow_runs`). Gitea API v1 has no run-level resource at all, so the three
  keys are now unmapped and raise the repo's own `UnsupportedResource` teaching
  error instead of a 404 nobody can act on.
- 🔴 **The pipeline RCA reported a clean zero while it could not look.**
  `rca pipelines` returned `pipelinesEvaluated: 0, pipelines: []` — a confident
  "nothing is failing" — on a server that held a genuinely failed job, because
  the 404 came back as an `{"error": ...}` envelope and
  `.get("pipelines", [])` read it as empty. That is bug class #3: a failure
  presented as health. `pull_failed_pipelines` now raises `PipelineProbeFailed`,
  so the RCA reports why it could not look.
- 🔴 **Every governed write exited 0 on failure.** All 12 CLI write call sites
  printed the governed payload without checking it, so `artifacts delete`
  printed "Resource 'artifacts_delete' is not available on platform 'gitea'"
  and still exited 0 — a script could not tell the write had not happened. The
  same class was already fixed in the proxmox / xcpng / veeam / truenas
  siblings; this repo had not been swept. Now routed through `emit_governed`,
  which mirrors what `dry_run_preview` already did for previews. Verified live:
  exit 1 on a refused write, 0 on a successful read.

**What Gitea genuinely cannot do, and is now reported as such**: instance-wide
runner listing (the API is repo/org/user-scoped only — there is no admin runner
endpoint) and bulk artifact deletion (only `DELETE .../artifacts/{id}` exists).

**Not verified, with a measured reason**: `delete_artifacts` could not be
exercised here because Gitea's artifact API stayed empty — `upload-artifact@v3`
reported success (200003 bytes) yet neither `/actions/artifacts` nor
`/actions/runs/{run}/artifacts` ever listed it, and `@v4` fails outright on
act_runner v0.6.1. That is a Gitea/act_runner limitation, not a tool defect.

## Governance hardening — local synthetic verification (2026-10-30)

The shared governance tests exercise a durable `pending` row before a write, refusal when the audit DB cannot persist that row, a visible pending row after finalization failure, explicit reconciliation to `unknown`, async/preview parity, result minimization, and metadata-only telemetry with `AIOPS_WORKFLOW_ID`. The tests use a temporary SQLite DB and synthetic tools; they do not claim a new live upstream write was performed. Existing audit rows and rotated archives from earlier releases are not automatically scrubbed. A pending intent from another process is never auto-reconciled. On POSIX the rotation/intent lock spans processes; on Windows it currently protects only threads in this process.


## MCP execution outcome consistency — 2026-12-27

The shared adapter now executes the SDK tool callable once without result
conversion, waits for the original governed value to complete audit/undo,
then uses SDK metadata conversion and projects explicit execution errors or
outcomeUnknown into isError=true. Ordinary business lists or strings are not
classified by searching their content. Legacy list/text failures have internal
carriers; JSON shapes are retained. Unknown list failures add outcomeUnknown
and the existing verify-before-retry note to their error item. Audit keeps
summary-only error/unknown metadata and does not record false failure undo.
This corrects implementation of the existing outcome contract; no authorization
switch, approval gate, audit bypass or automatic retry was introduced.

The new test_mcp_execution_outcomes.py regressions fail against this repository's
pre-fix HEAD. They cover explicit unknown without an error field, null and
nested item-error successes, raw value compatibility and real stdio sessions.
A synthetic mutation checks durable pending intent before its one execution,
final audit status and no undo on failure. Synthetic failures use this tool's
own existing exception classification; no production requests or faults are
involved. Read-only previews have no uncertain-exception handler and skip that
specific case while still testing explicit unknown result projection. These
are local protocol tests, not newly claimed live platform acceptance.

Release validation for 0.14.2: 408 passed in 146.08s (0:02:26). Ruff, Bandit (zero Medium+)
and all five root gates passed. Fresh outside-checkout wheel installation with
site-packages imports and the resolved MCP SDK passed the outcome suite;
additional declared-return-schema regressions passed in source and installed
environments. This is local protocol evidence, not new live platform testing.


## CLI input and current documentation — 2026-12-29

The new `test_cli_secure_inputs.py` contract covers encrypted stdin storage,
hidden-prompt compatibility, legacy argv warnings on stderr, whitespace and
line-ending handling, bounded reads, and failure before password resolution
or storage for invalid inputs. These use synthetic credentials and isolated
stores; they add no live platform acceptance or production fault evidence.
The original credential path failed the new regressions before the correction.

Current installation examples and capability claims were reviewed separately
from historical verification records. Vendored governance source, platform
operations, authorization, risk levels, budgets and undo design are unchanged.
Full release validation and actual channel acceptance are recorded separately.

Release-candidate validation after the 0.14.3 bump: the locked full
suite passed (452 collected cases), Ruff passed, and Bandit reported zero
Medium-or-higher findings. A fresh outside-checkout installation of the built
wheel matched all Python source hashes and passed the MCP outcome tests.
All 35 tool suites and all five handbook gates passed for this batch.
