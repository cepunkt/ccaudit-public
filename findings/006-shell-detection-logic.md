# Finding 006: Complete Shell Execution Pipeline — Source Analysis
> Severity: INFORMATIONAL
> Date: 2026-03-02
> Updated: 2026-03-04
> CC Version: 2.1.63 (initial), 2.1.66 (source analysis)

---

## Summary

Full deobfuscation of CC's shell detection, snapshot creation, command
execution, and session environment pipeline extracted from compiled binary
(v2.1.66, 237MB ELF) via `strings` and byte-offset reading.

This finding documents the **complete mechanism chain** enabling Findings
001, 002, 003, 004, and 010. The full technical reference is maintained
separately:

> **Source analysis**: `/data/Repos/tmp/sandbox-setup/cc-source-analysis.md`
> Contains deobfuscated function bodies, environment variable reference,
> and complete function name mapping table.

## Function Name Mapping

Key deobfuscated functions in the execution pipeline:

| Obfuscated | Deobfuscated | Role |
|---|---|---|
| `Mh1` | `detectShell` | Shell binary resolution |
| `GwA` | `isExecutable` | Executable check (stat + fallback exec) |
| `EwA` | `createShellSnapshot` | Main snapshot creator |
| `fwA` | `getShellConfigPath` | Config path — **ZDOTDIR ignored** |
| `yHH` | `getShellConfigPaths` | Config paths — ZDOTDIR respected (alias installer only) |
| `Ih1` | `buildSnapshotScript` | Snapshot shell script assembly |
| `Ah1` | `buildConfigSnapshotContent` | Functions, options, aliases capture |
| `Lh1` | `buildPathAndRgContent` | PATH export + bundled ripgrep setup |
| `oP$` | `executeShellCommand` | Bash tool entry point |
| `LHD` | `createBashProvider` | Provider singleton (caches shell + snapshot) |
| `UII` | `getSessionEnvironment` | Session env loader (hook scripts) |

## Pipeline Overview

### 1. Shell Detection (`Mh1`)

Resolution order:
1. `CLAUDE_CODE_SHELL` env var (must contain "bash" or "zsh", must pass `GwA`)
2. `process.env.SHELL` (user's login shell)
3. `which` lookup for zsh and bash
4. Standard paths: `/bin`, `/usr/bin`, `/usr/local/bin`, `/opt/homebrew/bin`
5. Preference: user's shell type first, then the other; zsh default if SHELL unset
6. Fatal error if nothing found

### 2. Snapshot Creation (`EwA`)

1. Config path resolved via `fwA` — always `os.homedir()` + `.zshrc`/`.bashrc`
   (**ZDOTDIR ignored**, see Finding 003)
2. Snapshot file: `~/.claude/shell-snapshots/snapshot-{type}-{timestamp}-{random6}.sh`
3. Script built via `Ih1`, capturing:
   - All user shell functions (excluding `_`-prefixed internals)
   - Shell options (`setopt`/`shopt`)
   - Up to 1000 aliases
   - Full PATH
   - Bundled ripgrep wrapper if `rg` not available
4. Executed with `-c -l` (command mode + login shell — sources `.zprofile`, `.zlogin` etc.)
5. Environment: `process.env` spread unless `CLAUDE_CODE_DONT_INHERIT_ENV` set
6. Timeout: 10 seconds. Max buffer: 1MB.
7. Cleanup registered via `WB` (unreliable — see Finding 004)

### 3. Command Execution (`oP$`)

For every Bash tool invocation:

1. Shell provider retrieved (cached singleton via `Gh1`)
2. Snapshot existence verified (`fs.access`) — recreated if missing
3. Command chain assembled:
   ```
   source <snapshot> && <session-env> && <glob-disable> && eval <command> && pwd -P >| <cwd-file>
   ```
4. Spawn flags:
   - With snapshot: `["-c", commandString]` (no `-l`)
   - Without snapshot: `["-c", "-l", commandString]` (login fallback)
5. Environment: **`process.env` spread unconditionally** — `DONT_INHERIT_ENV` has no effect here
6. Additional vars injected: `CLAUDECODE=1`, `GIT_EDITOR=true`, sandbox overrides

### 4. Session Environment Injection (`UII`)

Additional shell scripts injected into every command chain, after snapshot
source and before user command:

**Sources (in order):**
1. `CLAUDE_ENV_FILE` env var — points to a file, contents read as shell script
2. Hook files from `~/.claude/session-env/{sessionId}/`:
   - `setup-hook-{N}.sh` (sorted by N, ascending)
   - `sessionstart-hook-{N}.sh` (sorted by N, ascending)

Scripts concatenated and cached. Executed in every Bash tool command chain.
This mechanism allows arbitrary code injection into every command CC runs.

## Key Architectural Issues

### Asymmetric Environment Handling

| Operation | `DONT_INHERIT_ENV` | `process.env` |
|---|---|---|
| Snapshot creation (`EwA`) | Checked — uses `{}` if set | Conditionally inherited |
| Command execution (`oP$`) | **Not checked** | **Always inherited** |

The flag name implies environment inheritance is prevented. It is not.
Only snapshot creation is affected.

### Inconsistent ZDOTDIR

| Function | Purpose | ZDOTDIR |
|---|---|---|
| `fwA` | Snapshot config path | **Ignored** — hardcodes `os.homedir()` |
| `yHH` | Alias installer config path | Respected |

Users with custom ZDOTDIR get their `$HOME/.zshrc` sourced for snapshot
creation (which may not exist or may be a different config), while the
alias installer correctly finds their actual `.zshrc`.

### Snapshot Recreation

Deleting the snapshot mid-session is not a mitigation — `buildExecCommand`
checks `fs.access()` on every Bash tool call and triggers `EwA` again if
the file is missing.

### Login Shell Side Effects

Snapshot creation uses `-l` flag, meaning the shell sources its full login
chain (`.zprofile`, `.zlogin`, `.bash_profile`) before the capture script
runs. This may trigger user-defined login actions (network mounts, daemon
checks, notification fetches) as a side effect of CC startup.

## Timeouts and Limits

| Parameter | Value | Context |
|---|---|---|
| Snapshot creation timeout | 10 seconds | `reI = 1e4` |
| Command execution timeout | 30 minutes | `Eh1 = 1800000` |
| Snapshot max buffer | 1MB | `maxBuffer: 1048576` |
| Alias capture limit | 1000 | `head -n 1000` |
| Shell options limit | 1000 | `head -n 1000` |

## Audit Methodology

Analysis performed on v2.1.66 binary (237MB, ELF 64-bit SEA executable)
using `strings` extraction and byte-offset reading for complete function
bodies. No decompiler used — all code reconstructed from plaintext
strings embedded in the binary.

Function name mapping established through cross-referencing call patterns,
string literals, and behavioral observation.
