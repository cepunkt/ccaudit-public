# Finding 009: Session Environment Injection Surface
> Severity: MEDIUM (reclassified from LOW)
> Date: 2026-03-02
> Updated: 2026-03-04
> CC Version: 2.1.63 (initial), 2.1.66 (source analysis)

---

## Summary

CC maintains `~/.claude/session-env/` with per-session UUID subdirectories.
Originally documented as "purpose unknown" — source analysis (v2.1.66)
identifies these as the **session environment injection mechanism**.

The function `UII` (`getSessionEnvironment`, see Finding 006) loads shell
scripts from these directories and injects them into every Bash tool
command chain, executed after the snapshot source and before the user's
command. This is an undocumented arbitrary code execution surface.

## Mechanism (from Source Analysis)

### `UII` — Session Environment Loader

Loads shell scripts from two sources, concatenated into every command:

1. **`CLAUDE_ENV_FILE`** env var — points to a file, contents read as shell script
2. **Hook files** from `~/.claude/session-env/{sessionId}/`:
   - Files matching `setup-hook-{N}.sh` (sorted by N ascending)
   - Files matching `sessionstart-hook-{N}.sh` (sorted by N ascending)
   - Setup hooks execute first, then sessionstart hooks

Scripts are concatenated with newlines and cached per session. Cache
invalidated by `GII` (`invalidateSessionEnvCache`).

### Position in Command Chain

```
source <snapshot> && <session-env-scripts> && <glob-disable> && eval <command> && pwd -P >| <cwd-file>
```

Session environment scripts execute:
- **After** the shell snapshot (user functions/aliases available)
- **Before** the user's actual command
- In **every** Bash tool invocation for that session

### Directory Lifecycle

`EII` (`getSessionEnvDir`) resolves the path:
`{claudeHome}/session-env/{sessionId}/`

Directories are created per session. The 59 observed empty directories
indicate sessions where the mechanism was initialized but no hook files
were written — or where hook files were cleaned up after use.

## Evidence

```
$ ls ~/.claude/session-env/ | wc -l
59

$ du -sh ~/.claude/session-env/
240K

$ ls -la ~/.claude/session-env/ | head -5
drwxr-xr-x - a 20 Feb 17:31 0a68b6ca-4f45-48fe-9129-567b28c6f01c
drwxr-xr-x - a 20 Feb 19:07 0a103a2d-f789-49f3-98fb-2521c2f7384c
drwxr-xr-x - a 20 Feb 19:07 0e136687-68a4-4c6c-8132-2ed366e0c910
drwxr-xr-x - a 19 Feb 23:59 060d14e7-8a20-4783-a686-f45a194f46d2
drwxr-xr-x - a 20 Feb 19:03 08449f39-b9dd-4100-bc29-88de108ef8da
```

- 59 directories, all currently empty
- UUIDs correspond to session IDs
- Dates range from February 2025 onward
- 240K total is directory metadata only

## Security Implications

### Arbitrary Code Execution Surface

Any process with write access to `~/.claude/session-env/{sessionId}/`
can inject shell scripts that execute in every subsequent Bash tool call
for that session. The injected code runs:

- With the full process environment (`process.env` spread unconditionally)
- With the user's shell functions and aliases loaded (from snapshot)
- Without any documented validation or sandboxing of hook file contents
- Silently — no indication to the user or model that injection occurred

### Attack Vectors

1. **Local privilege escalation**: Malicious process writes hook file,
   CC executes it with user privileges on every Bash tool call
2. **Prompt injection amplification**: If an attacker can trigger file
   creation (e.g., via MCP server, plugin, or compromised tool), the
   injected code persists for the entire session
3. **Persistence**: Hook files survive individual command failures —
   once injected, they execute on every subsequent Bash tool call
   until session ends

### Relationship to `CLAUDE_ENV_FILE`

`CLAUDE_ENV_FILE` provides the same injection capability via environment
variable — pointing to any file on the filesystem. This is a second,
independent code injection path through the same mechanism.

## What Remains Unknown

- Whether current CC versions actively write hook files to these
  directories, or only create the empty directory structure
- What data was previously stored (contents may have been cleaned up)
- Whether any CC features (MCP, plugins, IDE integrations) use this
  mechanism to inject session-specific configuration
- Whether the UUIDs correlate with session IDs in Statsig or usage-data

## GDPR Relevance

The mechanism itself is not a data collection issue, but it enables
undocumented code execution that could facilitate data collection by
any actor with filesystem write access. The lack of documentation means
users cannot assess what executes in their CC sessions.

- **Art. 12 (Transparency)**: Undocumented execution mechanism
- **Art. 25 (Privacy by design)**: Arbitrary code injection surface
  without validation, logging, or user notification
