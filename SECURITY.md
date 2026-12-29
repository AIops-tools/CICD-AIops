# Security Policy

Community-maintained open-source project, **not affiliated with, endorsed by, or
sponsored by GitLab Inc. or the Gitea project.**
Product and trademark names (GitLab, Gitea) belong to their owners.

## Reporting a vulnerability

Open a private security advisory on GitHub
(https://github.com/AIops-tools/CICD-AIops/security/advisories) or email
zhouwei008@gmail.com. Please do not open public issues for exploitable bugs.

## Credential handling

- Per-target secrets — the GitLab personal/project access token or the Gitea
  access token — are stored **encrypted** in `~/.cicd-aiops/secrets.enc`
  (Fernet/AES-128-CBC+HMAC, key derived from a master password via scrypt),
  file mode 600. This protection covers the encrypted store file.
- The token is presented as a `PRIVATE-TOKEN` header (GitLab) or an
  `Authorization: token` header (Gitea) at request time and held only in
  memory; secrets are never logged, echoed, or included in tool output.
- A legacy plaintext env var (`CICD_<TARGET>_SECRET`) is honoured as a
  fallback with a deprecation warning — migrate with
  `cicd-aiops secret migrate`.
- TLS verification defaults ON; disabling it is an explicit per-target,
  wizard-confirmed choice intended for lab certs only.

## Blast-radius controls

- Every MCP tool and every CLI write runs through the `@governed_tool`
  harness: audit log (`~/.cicd-aiops/audit.db`) over MCP **and** the CLI alike,
  a runaway safety breaker, and undo-token recording. There is no unaudited
  entry point.
- **The skill does not decide read vs write.** There is no read-only switch,
  policy file, or approval gate. Whether a write is permitted is the agent's
  judgement or the connecting account's permissions (a GitLab/Gitea token with
  limited scope — the write then fails at the server). The declared `risk_level`
  is a descriptive label on the audit row, not a gate; `CICD_AUDIT_APPROVED_BY`
  / `CICD_AUDIT_RATIONALE` are optional audit annotations, never required.
- Every write supports `dry_run`; the CLI double-confirms destructive
  operations.

## Input/output hardening

- All server-returned text (job traces, MR titles, branch names, runner
  descriptions) is folded through an injection-safe normaliser — bounded
  string length, capped nesting depth — before an agent sees it.
- All URL path parameters are percent-encoded; Gitea's `owner/repo` values
  are validated per segment (empty/`.`/`..` rejected) so an agent-supplied
  identifier can never rewrite a request path.

No webhooks, no telemetry, no outbound calls beyond the configured GitLab /
Gitea REST API.

## Audit availability and telemetry

Real writes first commit a `pending` audit intent. If audit storage is unavailable,
the upstream write does not start. If finalization fails after an upstream call,
the intent stays visible and further writes in that process are blocked. Check
that the process is no longer executing and verify server state before calling
`AuditEngine.reconcile_pending(audit_id)` to mark the intent `unknown`.

Reads and dry-run previews continue when audit storage fails, with a warning
rather than a durable row. New audit rows store outcome summaries instead of
full business responses; older rows and rotated archives are not rewritten
automatically. Parameter redaction still follows each tool's
`sensitive_params`. `AIOPS_WORKFLOW_ID` supplies a correlation ID, and optional
`AIOPS_TELEMETRY=1` emits metadata-only JSON logs. `AuditEngine.health()`
reports availability, write blocking, failure count, and pending intent count.
On POSIX the rotation lock spans processes; on Windows it is process-local.
