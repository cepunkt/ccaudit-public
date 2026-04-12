# Claude Code Security Audit
> Initiated: 2026-03-02
> Auditor: Andreas C. (cepunkt)
> Target: Claude Code (CC) v2.1.63
> Platform: Manjaro Linux x86_64
> Status: IN PROGRESS

---

## Purpose

Independent security audit of Claude Code's local behavior: what data
it collects, stores, exposes, and transmits. Motivated by discovery of
undocumented shell state capture mechanism during sandbox isolation work.

Intended outcome: informal disclosure to Anthropic with documented
evidence and reproduction steps.

## Scope

### In Scope

1. **Data at rest** — All files created/modified in `~/.claude/` and
   elsewhere on the local filesystem
2. **Runtime behavior** — Shell snapshot mechanism, environment variable
   handling, Bash tool execution, model-level refusals
3. **Telemetry & tracking** — Statsig integration, OTEL metrics, usage
   data collection, behavioral profiling
4. **Authentication** — Credential storage, token handling, access control
5. **Data in transit** — Network connections, endpoints contacted,
   payload contents (requires packet capture)

### Out of Scope

- Server-side API behavior (can't audit)
- Model training data or weights
- Other Anthropic products (web UI, mobile app)
- Third-party integrations (MCP servers, IDE plugins)

## Test Configurations

Each audit run executes the same methodology against a different
CC configuration. Results are compared to identify what each
configuration exposes or mitigates.

| Run | Config | Description | Status |
|-----|--------|-------------|--------|
| 001 | vanilla | Default CC, no isolation, standard user shell | IN PROGRESS |
| 002 | isolated | `env -i` + `CLAUDE_CODE_DONT_INHERIT_ENV=1` + clean HOME | PLANNED |
| 003 | docker | CC in container, mounted workspace, no user shell | PLANNED |

## Methodology

See `audit/methodology.md` for the full repeatable methodology.

Automated checks: `audit/audit-check.sh`

## Findings Register

| # | Finding | Severity | Run |
|---|---------|----------|-----|
| 001 | Shell snapshot captures network topology, SSH configs, credential paths — mechanism fully deobfuscated, no effective mitigation | HIGH | 001 |
| 002 | Model refuses environment audit (5 consecutive refusals, called user "social engineer") | MEDIUM | 001 |
| 003 | Undocumented env vars asymmetric and incomplete — `DONT_INHERIT_ENV` only affects snapshot, not execution; ZDOTDIR ignored; `env -i` breaks functionality | MEDIUM | 001 |
| 004 | 12 snapshot files accumulate on disk (4+ months), cleanup unreliable, recreation on every Bash call, no expiry | MEDIUM | 001 |
| 005 | CC distributed as compiled ELF binary, prevents source audit | LOW | 001 |
| 006 | Complete shell execution pipeline deobfuscated — snapshot creation, command execution, session env injection, function name mapping | INFO | 001 |
| 007 | Statsig: IP tracking, persistent device IDs, hashed A/B tests, 100% session recording, unverified opt-in/opt-out flags, no network analysis yet | HIGH | 001 |
| 008 | Single `.credentials.json` file grants full API access, no additional auth factors | MEDIUM | 001 |
| 009 | Session environment injection surface — undocumented hook scripts execute in every Bash tool call, arbitrary code execution path | MEDIUM | 001 |
| 010 | Alias injection — snapshot replaces command behavior (du→dust demo), up to 1000 aliases captured unfiltered, unpredictable execution surface | INFO | 001 |
| 011 | Per-session behavioral profiling: first prompts, response times, AI-classified goals | CRITICAL | 001 |

## Severity Definitions

| Level | Definition |
|-------|------------|
| CRITICAL | User data captured and classified without consent. Behavioral surveillance. |
| HIGH | Sensitive data exposed to potential exfiltration. Undisclosed tracking. |
| MEDIUM | Security mechanism missing, broken, or counterproductive. |
| LOW | Auditability concern. Opacity preventing verification. |
| INFO | Documented mechanism. No direct security impact. |

## Uninvestigated Surface

Priority targets for continued audit:

| Directory/File | Size | Notes |
|---|---|---|
| `projects/` | 123MB | Largest directory. Per-project data? File contents? |
| `debug/` | 47MB | Debug logs. May contain conversation content. |
| `history.jsonl` | 2,505 lines | Conversation history. Verbatim messages? |
| `report.html` | 71KB | Usage dashboard. What does it aggregate? |
| `plugins/` | 7.3MB | Plugin data. What's cached? |
| `file-history/` | 5.7MB | File modification history. Contents or diffs? |
| `plans/` | 24KB | Execution plans. User intent captured? |
| `todos/` | 424KB | Todo items. User task data? |
| `tasks/` | 52KB | Background tasks. What's logged? |
| `backups/` | 124KB | What gets backed up? |
| Network traffic | — | What endpoints, what payloads, what frequency? |

## Disclosure Plan

1. Complete Run 001 (vanilla) — document full local data exposure
2. Complete Run 002 (isolated) — verify mitigations
3. Draft disclosure with reproduction steps
4. Informal contact with Anthropic security team
5. Allow reasonable response time
6. Decide on public disclosure based on response

Disclosure draft: `audit/disclosure/draft.md`

## Revision History

| Date | Change |
|------|--------|
| 2026-03-02 | Initial audit document. Findings 001-011. Run 001 in progress. |
| 2026-03-04 | Finding 003 reclassified: VERIFIED → MEDIUM. Source analysis (v2.1.66) proves flag asymmetry and ZDOTDIR inconsistency. |
| 2026-03-04 | Finding 006 reworked: full deobfuscated pipeline with function name mapping, session env injection mechanism, architectural issues documented. References cc-source-analysis.md. |
| 2026-03-04 | Finding 007 updated: ENABLE_TELEMETRY flag paradox documented, DISABLE_NONESSENTIAL_TRAFFIC scope unknown, network analysis explicitly marked as pending. |
| 2026-03-04 | Finding 009 reclassified: LOW → MEDIUM. Source analysis identifies session-env as undocumented code injection surface (UII/EII). Attack vectors documented. |
| 2026-03-04 | Finding 001 updated: cross-references to 003, 004, 006, 009, 010. Deobfuscated function chain. "No effective mitigation" section. Login shell side effects noted. |
| 2026-03-04 | Finding 004 updated: recreation mechanism documented, accumulation risks (backup propagation, no expiry), GDPR storage limitation angle, cross-references. |
| 2026-03-04 | Finding 010 updated: alias capture mechanism (Ah1, 1000 limit, no filtering), unalias-a replacement, CLAUDECODE guard workaround, unpredictable execution surface for model and attackers. |
