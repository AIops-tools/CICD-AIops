# Changelog

## v0.14.5 — 2026-12-31

- Explain how to inject the master password at launch and protect process environments, legacy files and backups. Recommend trusted certificates and verified TLS for remote connections.
- Documentation and release metadata only. Runtime behavior and governance are unchanged.

## v0.14.4 — 2026-12-29

- Reject empty, null or undecodable JSON reads with an explicit API error. Keep legitimate empty write acknowledgements.
- Route malformed nonempty write responses through the existing uncertain-outcome path.
- Keep job trace and log responses as text, including legitimate empty logs.

## v0.14.3 — 2026-12-29

- Add bounded `secret set --stdin` input, retain hidden prompts and legacy `--value` compatibility, and warn about command-line exposure on stderr. Reject invalid or conflicting stdin before unlocking the credential store.
- Default current setup examples to TLS certificate verification and clarify encrypted-store scope and legacy plaintext cleanup.
- Clarify current audit persistence boundaries and retain historical verification evidence.

- Add layered PR/push CI, weekly full/compatibility runs, and full release checks with verified wheel artifacts.

## v0.14.2 — 2026-12-27

- Fixed execution failures and unknown outcomes being returned with a successful MCP envelope. Governance completes on the original result before one SDK conversion; the operation executes once.
- Explicit legacy list/text failure carriers preserve JSON shapes while recording truthful error/unknown audit summaries and avoiding false undo records. Ordinary business lists, nested item errors and literal text remain successful.
- Added direct and actual stdio regressions for outcome flags, audit results, a single durable intent, one execution, success boundaries and raw value compatibility. Authorization, durable-intent enforcement, budgets and undo policy are unchanged.

## v0.14.1 — 2026-11-06

- Clarified the searchable display name to identify the supported products. Install IDs and API behavior are unchanged.

## v0.14.0 — 2026-10-30

### Security and observability (BREAKING)
- **BREAKING:** Writes now require a durable audit intent before contacting the upstream platform. If the audit database cannot accept the intent, the write fails closed; a failed final audit update leaves an unresolved `pending` intent.
- Real writes now commit a durable `pending` audit intent before the upstream call. If audit storage is unavailable, the write does not start; a failed final update leaves a visible pending intent and blocks further writes in that process.
- Audit rows retain outcome metadata instead of full business responses. `AIOPS_WORKFLOW_ID` links calls across a workflow; optional `AIOPS_TELEMETRY=1` emits metadata-only JSON events and `AuditEngine.health()` reports audit failures and pending intents.


## v0.13.0 — 2026-10-15

### Fixed
- Gitea: `stale_work_audit` listed the **default branch** as stale with "Delete
  the branch", and could report the default branch as unprotected while it was
  protected. Gitea's branch rows carry no `default` key, which was read as
  false; the default branch is now also recognised by the repository's
  `default_branch` name.
- Runners: a runner without the deprecated `online` flag was reported as
  offline. `online` now falls back to `status` (online / offline / stale /
  never_contacted) and is `null` when neither is reported; `runner_health_rca`
  reports such a runner as "state not reported", not as an outage.
- `list_branches` on Gitea reported the default branch as `default: false`;
  the flag is now `null` when the platform does not report it. `cicd_overview`
  adds `runnersStateUnknown` so runners of unknown state are not read as
  offline, and the older GitLab status `not_connected` counts as not online.

## v0.12.0 — 2026-10-15

### Fixed
- The MCP server moved from a top-level `mcp_server` package to
  `cicd_aiops.mcp_server`. Every AIops tool used to ship its own top-level
  `mcp_server`, so installing two of them into one environment merged the two
  into one package: `cicd-aiops-mcp` could start another tool's server, and
  `cicd-aiops undo` wrote audit and undo rows into the other tool's home
  directory. Installs through `uvx`, the Claude Code plugin or the OpenClaw
  bundle were isolated and unaffected. The `cicd-aiops-mcp` command is
  unchanged; only code that imported `mcp_server` directly must now import
  `cicd_aiops.mcp_server`.

## v0.11.0 — 2026-10-15

### Added
- MCP tool annotations derived from each tool's governance `risk_level`, so
  clients can gate approval from `tools/list` alone. `low` tools advertise
  `readOnlyHint: true`; every other tool advertises `readOnlyHint: false` and
  `destructiveHint: true`. The `medium` tier includes deletes and hard
  power-offs, so a tool is never advertised as non-destructive on the strength
  of its tier. `idempotentHint` only repeats an explicit declaration. The exact
  level is published in `_meta` under `io.github.AIops-tools/riskLevel`. These
  are hints for the client; audit and undo are unchanged.

### Fixed
- `delete_artifacts`: when the artifact inventory read failed, the bulk delete
  still ran and recorded `{count: 0, bytes: 0, complete: true}` — an
  irreversible deletion recorded as having destroyed nothing — and the per-job
  form reported the same "0, complete" while deleting nothing because it could
  see nothing. Now the per-job form stops with an error, and the bulk form is
  refused unless `acknowledge_unknown_inventory=True`
  (CLI `--acknowledge-unknown-inventory`), in which case the inventory is
  recorded as unknown (`null`, `inventoryError`), never as zero. The dry-run
  preview refuses in exactly the same cases.

## v0.10.3 — 2026-09-15

### Fixed
- CLI commands that read the engine without calling an MCP tool now write an
  audit row, as every MCP call does: they run through the same `@governed_tool`
  harness, budget and runaway guard included. Before, an operator's CLI reads
  left no trace in `audit.db`, contrary to the documented guarantee that MCP
  and CLI are audited alike. A test fails if any engine command escapes it.

## v0.10.2 — 2026-09-12

### Changed
- **The ClawHub bundle plugin moved from `@aiops-tools/cicd-aiops` to
  `@zw008/cicd-aiops`**, matching the publisher the skill has always been under.
  ClawHub cannot move a package between scopes — the scope is the publisher
  identity — so this is a republish under the new name; the old name is
  withdrawn. Install with:
  `openclaw plugins install clawhub:@zw008/cicd-aiops`. Nothing about the Python
  package, the CLI, the MCP server or the Claude Code plugin changes.

## v0.10.1 — 2026-09-12

### Added
- **The OpenClaw install path is documented.** The ClawHub bundle channel went
  live but neither the README nor this skill said how to install from it:
  `openclaw plugins install clawhub:@aiops-tools/cicd-aiops`. States the `uvx`
  prerequisite (without it the skill installs but reports `Visible to model:
  no`) and that the MCP server is pinned to this exact release.
- **Where an exported master password lives** is now stated next to the
  instruction to export it: readable by every process the shell starts, and
  kept in shell history.

## v0.10.0 — 2026-09-12

### Added
- **Installable as a Claude Code plugin.** `.claude-plugin/plugin.json` plus a
  root `.mcp.json` make this repo a plugin, so `/plugin install cicd-aiops@aiops-tools`
  delivers the skill and registers the MCP server in one step. The server is
  pinned to the exact package version the manifest declares, so an audit row
  stays traceable to the code that produced it. Nothing about the tool itself
  changed — the CLI and the standalone MCP server work exactly as before.
- **Installable from ClawHub as an OpenClaw bundle plugin** (`@aiops-tools/cicd-aiops`): one install delivers the skill *and* its MCP
  server, pinned to this exact release. `clawhub.ai/plugins`.

### Fixed
- **The skill was invisible to the model in OpenClaw.** Its metadata
  declared `requires.config` (OpenClaw reads that as config *keys*, not file
  paths, so it can never be satisfied), `requires.env` and `requires.bins`
  naming our own CLI — which a plugin user never has on PATH — plus a
  `primaryEnv` that turned a config path into an API-key prompt. Measured on
  OpenClaw 2026.6.35: `Visible to model: no`. It now requires
  `anyBins: [cicd-aiops, uvx]` — either one suffices — with every variable kept
  in `optional.env` (still declared, no longer a load gate), which the same
  command reports as `Visible to model: yes`.
## v0.9.0 — 2026-08-10

### Fixed
- **An undetermined outcome no longer exits as a plain failure.** A write whose response was lost carries *both* `error` and `outcomeUnknown`, and the harness deliberately judges unknown first when writing the audit row — the change may have taken effect, so a blind retry could apply it twice. The CLI guard judged `error` first, so the audit said "may have taken effect" while the exit status told a script it had not happened. The two layers now agree (exit 2, not 1), and a test pins the ordering so it cannot silently flip back.
- **`delete_artifacts` reported an irreversible destruction that had not happened** (bug class #13 — submitted is not completed). GitLab answers the project-wide bulk delete with **202 Accepted**: it queues the work and later removes only the artifacts it considers *eligible*, keeping locked ones. The tool treated the call as done, returned `priorState` as "what was destroyed", and the audit row said `ok`. Measured on GitLab 19.2.1: 202 came back, and **100 seconds later all seven artifacts were still present** — an audit trail asserting a deletion that never occurred, which is the worst shape this defect can take. The bulk path now returns `outcomeUnknown`, reports the figure as `inventoryAtRequest` (an upper bound, not a receipt), explains that the server decides eligibility, and the CLI exits 2. The per-job path is genuinely synchronous — verified removing real artifacts — and still reports a confirmed result.
- **The per-job delete over-counted what it destroyed.** A job's log is listed among its artifacts but is *not* removed by that endpoint: after a real delete, every `job.log` (`file_type: "trace"`) was still there while `priorState` claimed all seven files were gone. Traces are now excluded from the destroyed count, and `fileType` is carried on every artifact row so a caller can tell them apart.
- **The dry-run of that HIGH-risk delete could never say how many artifacts it would remove.** It read `currentCount` from the inventory's `total` key — a key the listing envelope deliberately does not have — so the one number an operator needs before an irreversible deletion was always `null`. It now reads `artifactsFound`, which counts every artifact found rather than just the returned page.
- **Artifact sizes are integers** (bug class #2). `sizeBytes` and `totalBytes` rendered as floats (`374.0`) although GitLab reports ints; the storage RCA's byte totals had the same defect from `0.0` accumulator seeds. An earlier round fixed only the write path and the changelog implied the whole surface — the read path was still wrong.
- **The CLI exits 2 on an undetermined outcome**, matching the rest of the line: `emit_governed` only knew about `{"error": ...}`, so a queued-but-unconfirmed write exited 0.

## v0.8.0 — 2026-08-10

### Fixed
- **The entire pipeline surface was broken on Gitea.** `pipelines`, `pipeline` and `pipeline_jobs` were mapped to `/api/v1/repos/{project}/actions/runs` and its children — paths that **do not exist on any Gitea** (confirmed against 1.24.7's own `swagger.v1.json`, where the only `/actions/runs/...` path is `/{run}/artifacts`). Every pipeline call 404'd on a real server. Gitea API v1 has no run-level resource — `/actions/tasks` is the per-**job** listing, whose rows share a `run_number` despite the payload calling them `workflow_runs` — so the three keys are now unmapped and raise the teaching `UnsupportedResource` error naming what the platform does offer.
- **The pipeline RCA reported a healthy zero while it could not look.** `rca pipelines` returned `pipelinesEvaluated: 0` with an empty list on a server holding a genuinely failed job, because the failed listing came back as an `{"error": ...}` envelope and `.get("pipelines", [])` read it as "none". A probe that never ran must not be summarised as health: `pull_failed_pipelines` now raises `PipelineProbeFailed` with the underlying reason.
- **Governed writes exited 0 when they failed.** All 12 CLI write call sites printed the governed payload without inspecting it, so a rejected or failed write — `artifacts delete` refusing on Gitea, for instance — was reported on stdout with exit code 0, and no script could tell it had not happened. They now go through `emit_governed`, which mirrors the error handling `dry_run_preview` already applied to previews. The same defect class was fixed earlier in the proxmox / xcpng / veeam / truenas siblings; this repo had not been swept.
- **`delete_artifacts` reports the destroyed byte total as an int, not a float** (bug class #2). `priorState.bytes` summed `sizeBytes` through the float helper `num()`, so a byte count came back as e.g. `300.0` — arithmetically right, semantically wrong. Now uses `as_int`; a regression test asserts the type (equality cannot catch `300 == 300.0`). Found by enumerating the write path across the line after the same defect surfaced in queue-aiops's `kill_client`.

## v0.7.0 — 2026-08-03

### Fixed
- **`undo apply` replays against the target the original write ran on.** It dispatched the inverse against whatever target the *caller* named — in practice the config's first entry — while the write's own target sat unused in the undo record. On a multi-target config the inverse therefore ran against the wrong host; it only looks harmless because the resource usually is not there, but two hosts holding the same name and the inverse **succeeds on the wrong one, silently**. An explicitly named target still wins. Line-wide: all 24 copies had the identical defect. Caught live in container-host-aiops, where a stop recorded against a Podman target replayed against a Portainer one.

## v0.6.0 — 2026-08-02

### Changed (BREAKING)
- **Requires MCP SDK 2.0** (`mcp[cli]>=2.0,<3.0`). `mcp.server.fastmcp` no longer exists in 2.0; the server is now built with `MCPServer` and reports its package version in the stdio handshake.

### Fixed
- **`undo apply` works from the CLI.** Every write tool is imported lazily inside its own CLI command, so a CLI-driven undo ran in a process where the inverse tool was never registered and failed with "inverse tool is not registered" — for every write tool. Only the MCP entry point, which imports the whole server, worked. Found while live-verifying against a real cluster.
- **An undetermined outcome is audited `unknown`, not `ok`.** The harness only classified a result as undetermined when the payload *also* carried an `error` key, so a write that looked successful but had not been confirmed was recorded as a success.
- **`as_int` no longer round-trips integers through float64**, which cannot represent values above 2**53 exactly. A line-wide sweep found only one of six vendored copies had actually been fixed after the original precision bug. The bool guard precedes the int short-circuit because `bool` subclasses `int` — otherwise `True` would be returned unchanged and serialised as `true` rather than a number.


## v0.5.0 — 2026-07-21

### Fixed
- `list_projects` surfaces each project's `name` and reports byte counts as integers (was float) — found live against real GitLab CE 19.2.

See RELEASE_NOTES.md for detail.


## v0.4.0 — 2026-07-21

### Changed (BREAKING)
- **Removed the authorization layer** — read-only mode, the approver gate, and rules.yaml deny are gone. The skill no longer decides read vs write; that is the agent's judgement or the connecting account's permissions. `<PREFIX>_READ_ONLY` now has no effect (a startup warning is logged); `<PREFIX>_AUDIT_APPROVED_BY`/`_RATIONALE` are optional audit annotations.
- The retained guarantee is **unbypassable audit over MCP and CLI alike** — no unaudited entry point. Harness = audit + runaway safety guard + undo + sanitize; `risk_level` is a descriptive audit label, not a gate.

See RELEASE_NOTES.md for tool-specific changes.


## v0.3.0 — 2026-07-20

### Fixed
- Harness: a write whose response is lost is audited `status=unknown`, not `error` — it may have taken effect. Undo tokens gain `effectVerified` (undo.db migrated in place).
- Harness: a dry-run no longer records an undo token, and no longer requires a named approver. Guards now run on the preview path.
- Truncated strings end in an ellipsis instead of being cut silently; error messages are capped at 800 chars, not 300.

See RELEASE_NOTES.md for the full detail.

## v0.1.2 — 2026-07-17

### Fixed
- runner_health_rca live-pull path called a nonexistent ops.analysis.pull_runners; now dispatches to ops.runners.pull_runners (the RCA raised AttributeError on live data before).

### Tests
- Coverage raised to ~91% (governance harness + ops/CLI/connection layers).

## v0.1.1 — 2026-07-17

### Fixed
- Added the MCP Registry ownership marker (mcp-name) to the README so the server publishes to the MCP Registry.

## v0.1.0 — 2026-07-17

Initial preview release.

- **Platforms**: self-managed GitLab (REST API v4, `PRIVATE-TOKEN`) and
  self-hosted Gitea (API v1, `Authorization: token`) behind a name-keyed
  platform registry; unsupported surfaces raise teaching errors.
- **Reads (16)**: server version + token identity + overview; projects with
  storage statistics; pipelines/runs, jobs, trace tails; runner fleet
  (GitLab); merge/pull requests, branches, protection rules, releases;
  artifact inventories with expiry.
- **Flagship analyses (4)**: `pipeline_failure_rca` (test-failure /
  dependency-network / runner-timeout / oom / script-error with evidence),
  `runner_health_rca` (offline/stale/paused, queue waits, tag saturation),
  `artifact_storage_bloat_analysis` (ranked storage + reclaimable bytes),
  `stale_work_audit` (idle MRs/branches, protection gaps).
- **Governed writes (6)**: `retry_pipeline` / `cancel_pipeline` (priorState
  status), `pause_runner` / `resume_runner` (reversible undo pair),
  `delete_artifacts` (risk=high, priorState bytes/count, irreversible),
  `update_branch_protection` (undo replays prior settings). All with
  `dry_run` previews; CLI writes double-confirm and run through the governed
  path (audited).
- **Governance harness** bundled: audit (`~/.cicd-aiops/audit.db`), policy
  engine with secure-by-default dual-control for high risk, token/runaway
  budgets, undo store, injection-safe output sanitisation.
- **Secrets**: encrypted store (`secrets.enc`, Fernet + scrypt), `init`
  wizard, `secret` commands; TLS verification defaults ON.
- 114 tests, mock-only (no live server validation yet).
