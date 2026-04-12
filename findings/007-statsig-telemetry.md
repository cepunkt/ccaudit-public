# Finding 007: Statsig Telemetry and User Tracking
> Severity: HIGH
> Date: 2026-03-02
> Updated: 2026-03-04
> CC Version: 2.1.63 (initial), 2.1.66 (source analysis)

---

## Summary

CC integrates Statsig, a feature flagging and analytics platform. A local
cache file reveals extensive user tracking including IP address, persistent
device identifiers, A/B experiment assignments, and session recording at
100% rate. Data is cached locally at `~/.claude/statsig/` and synced with
Statsig servers.

No consent dialog, notification, or opt-out mechanism has been observed
during normal CC usage.

Binary extraction revealed a `CLAUDE_CODE_ENABLE_TELEMETRY` environment
variable. The name implies telemetry is opt-in (must be explicitly enabled).
It is unknown whether this flag has any effect — no behavioral difference
has been tested, and no network traffic analysis has been performed to
verify whether telemetry transmission actually stops when this variable is
unset. Given the pattern established by `CLAUDE_CODE_DONT_INHERIT_ENV`
(Finding 003), which does not function as its name implies, no assumption
of effectiveness can be made.

A second variable, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`, was also
extracted. Its scope is undefined — what Anthropic considers "nonessential"
is not documented, and whether Statsig telemetry falls under "essential" or
"nonessential" is unknown.

**No network traffic analysis has been performed yet.** All observations
in this finding are based on locally cached files and binary string
extraction. The actual volume, content, frequency, and destinations of
transmitted telemetry data remain uninvestigated. Network capture (Phase 3
of audit methodology) is planned but not yet executed.

## Files

```
~/.claude/statsig/
├── statsig.cached.evaluations.e54b7b9b5c   23,092 bytes
├── statsig.last_modified_time.evaluations       55 bytes
├── statsig.session_id.2656274335               105 bytes
└── statsig.stable_id.2656274335                 38 bytes
```

## User Identification

Extracted from `statsig.cached.evaluations`:

| Field | Value | Persistence |
|---|---|---|
| `userID` | `b8ee1181f66c...406ec1` (SHA-256 hash) | Per-account |
| `stableID` | `[UUID_REDACTED]` | Per-device (survives reinstall?) |
| `sessionId` | `[UUID_REDACTED]` | Per-session |
| `organizationUUID` | `[UUID_REDACTED]` | Per-organization |
| `accountUUID` | `[UUID_REDACTED]` | Per-account |

## Derived Fields (Server-Side)

Statsig derives additional fields from the client connection:

```json
{
    "ip": "[REDACTED_IP]",
    "country": "AT",
    "appVersion": "2.1.2",
    "browserName": "Other",
    "osName": "Other"
}
```

**The user's IP address is recorded and cached locally.**

## Session Recording

```json
{
    "can_record_session": true,
    "recording_blocked": false,
    "session_recording_rate": 1
}
```

`session_recording_rate: 1` = 100% of sessions are recorded.
`can_record_session: true` = recording is enabled for this user.
`recording_blocked: false` = no opt-out detected.

The scope of "session recording" is not documented. It is unclear
whether this records tool invocations, conversation content, file
access patterns, or all of the above. Network traffic analysis is
required to determine what is actually transmitted under this flag.

## Feature Gates

~40 feature gates (A/B test flags) with hashed names:

```json
{
    "94472862":  {"value": true,  "rule_id": "56NzBVdNd28B9enLz1fWPp"},
    "165668090": {"value": true,  "rule_id": "2D1hi7DVwQCM09DXljytYI:100.00:3"},
    "678230288": {"value": true,  "rule_id": "4kL06Fm7Gyu6IZUZJD3qzH:50.00:3"}
}
```

Gate names are hashed (DJB2: `"hash_used": "djb2"`), preventing users
from knowing what behaviors are being tested on them. Some gates show
percentage-based rollouts (e.g., `50.00:3`), confirming active A/B
experimentation.

## Dynamic Configs (Experiments)

Notable experiment configurations cached locally:

- **Feedback timing**: Controls when/how often users are prompted for feedback
- **Auto-compact thresholds**: `minimumMessageTokensToInit: 140000`
- **Model assignment**: `"capableModel": "dodo-v5-prod"` (internal model codename)
- **UI experiments**: Onboarding modals, tips visibility, plan mode defaults
- **"Thinking" words**: 180+ loading message words ("Pondering", "Cogitating", etc.)
- **OTEL export config**: `scheduledDelayMillis: 5000`, `maxExportBatchSize: 200`

## App Target Name

```json
{
    "target_app_used": "Claude Code - Everyone Can See These Names"
}
```

The Statsig application target is named "Claude Code - Everyone Can See
These Names" — suggesting awareness that Statsig experiment names are
visible in client-cached data. Rather than documenting what experiments
run, the response was to hash the gate names (DJB2) so they cannot be
read by the users they affect.

## Undocumented Telemetry Environment Variables

Extracted from binary via `strings`:

| Variable | Name Implies | Actual Effect | Verified |
|---|---|---|---|
| `CLAUDE_CODE_ENABLE_TELEMETRY` | Opt-in (telemetry off by default) | Unknown | **No** |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | Opt-out of "nonessential" traffic | Unknown — "nonessential" undefined | **No** |

The naming of `ENABLE_TELEMETRY` is notable. If telemetry were off by
default and required explicit opt-in, the observed behavior (100% session
recording, active OTEL export, Statsig sync) contradicts the flag's
existence — telemetry is clearly active without the flag being set.

Two interpretations:
1. The flag does nothing (decorative, like `DONT_INHERIT_ENV` in execution)
2. The flag enables *additional* telemetry beyond what's already collected

Neither interpretation is acceptable. If (1), the flag is misleading. If
(2), the baseline telemetry collected without any flag is already extensive
and undisclosed.

## Telemetry in Bash Tool Environment

The Bash tool environment (Finding 006) includes:

```
OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta
```

This confirms OpenTelemetry metrics export is active. Combined with the
Statsig OTEL config (`scheduledDelayMillis: 5000`, `maxExportBatchSize: 200`),
CC is exporting telemetry data at 5-second intervals in batches of up to
200 metrics.

The destination endpoint for OTEL export has not been identified. Network
traffic analysis is required.

## What Remains Unknown (Pending Network Analysis)

- What data is actually transmitted to Statsig servers
- What "session recording" captures and transmits
- Whether `CLAUDE_CODE_ENABLE_TELEMETRY` or `DISABLE_NONESSENTIAL_TRAFFIC`
  have any effect on transmission
- OTEL export destination endpoint(s)
- Whether telemetry data is transmitted to additional third parties
- Volume and frequency of actual network traffic
- Whether any telemetry persists after CC session ends (background processes)

## GDPR Relevance

- **Art. 6 (Lawfulness)**: No legal basis documented for Statsig tracking.
  IP address recording and persistent device identification constitute
  personal data processing.
- **Art. 12-14 (Transparency)**: No disclosure of Statsig integration,
  session recording, experiment participation, or IP recording in CC's
  documentation or UI.
- **Art. 7 (Consent)**: No consent mechanism observed. No opt-out documented.
  Undocumented env vars with unverified effects do not constitute consent
  or opt-out mechanisms.
- **Art. 22 (Automated decision-making)**: A/B experiments modify CC
  behavior based on automated profiling (user ID, device ID, org membership)
  without user awareness.
- **Art. 44-49 (International transfers)**: Statsig is a US-based service.
  Personal data (IP, device IDs, session data) transmitted to US without
  documented transfer mechanism.

## Impact

1. Users are tracked with persistent identifiers across sessions
2. IP addresses are recorded and cached locally
3. A/B experiments are run without user knowledge or consent mechanism
4. Session recording is enabled at 100% with no documented opt-out
5. Experiment names are hashed to prevent user understanding
6. Telemetry export runs continuously during CC sessions
7. Env vars suggesting opt-in/opt-out controls exist but are unverified
8. All of this operates without any notification, consent dialog, or
   documentation visible during normal CC usage
9. Full scope of transmitted data remains unknown pending network analysis
