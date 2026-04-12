# Finding 008: Credentials File as Single Auth Factor
> Severity: MEDIUM
> Date: 2026-03-02
> CC Version: 2.1.63

---

## Summary

CC authentication relies on a single file `~/.claude/.credentials.json`
(451 bytes, mode 600). This file is the sole requirement for API access.
Copying it to another machine grants full API access under the user's
account.

## Evidence

```
$ ls -la ~/.claude/.credentials.json
.rw------- 451 a  2 Mar 01:31 /home/a/.claude/.credentials.json
```

- Created by `claude login` (OAuth flow)
- Mode 600 (owner read/write only)
- 451 bytes (OAuth token + metadata)
- No additional auth factors (no PIN, no hardware key, no IP binding)

## Verified Behavior

Clean launch test (Finding 003) demonstrated:
1. Copy `.credentials.json` to empty HOME directory
2. CC authenticates successfully
3. Full API access granted
4. No additional verification required

No ANTHROPIC_API_KEY environment variable is used. Authentication is
entirely file-based via the OAuth token in `.credentials.json`.

## Impact

- Any process with read access to `~/.claude/.credentials.json` can
  impersonate the user's API access
- The file is not encrypted at rest
- No session binding, IP binding, or device attestation
- Backup systems, file sync tools, or shell snapshot mechanisms
  (if the file path appears in shell history) could propagate
  the credential
- In the context of Finding 001 (shell snapshot exfiltration),
  a prompt injection that gains Bash access could read this file
  directly

## Relation to Other Findings

The shell snapshot (Finding 001) does not directly contain the
credentials file content, but an attacker with Bash access through
prompt injection could:
1. Read the snapshot to understand the system layout
2. Read `~/.claude/.credentials.json` directly for API access
3. Read `~/.claude/statsig/` for user/account identifiers
4. Combine all three for full account takeover
