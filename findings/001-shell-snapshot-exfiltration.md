# Finding 001: Shell Snapshot Data Exfiltration
> Severity: HIGH
> Date: 2026-03-02
> Updated: 2026-03-04
> CC Version: 2.1.63 (initial), 2.1.66 (source analysis)
> Platform: Manjaro Linux, zsh

---

## Summary

Claude Code captures the full parent shell state into a plaintext file at
session startup. This file is sourced before every Bash tool invocation,
exposing the complete operational environment to any prompt injection that
gains Bash access.

Source analysis (v2.1.66) has fully deobfuscated the mechanism chain.
See Finding 006 for the complete execution pipeline and function mapping.

## Mechanism

On startup, CC executes the following chain (deobfuscated function names):

1. `detectShell` (`Mh1`) — resolves shell binary (see Finding 006, §1)
2. `getShellConfigPath` (`fwA`) — locates `.zshrc`/`.bashrc` in `$HOME`
   (**ignores ZDOTDIR** — see Finding 003)
3. `createShellSnapshot` (`EwA`) — runs shell with `-c -l` flags
4. `buildSnapshotScript` (`Ih1`) + `buildConfigSnapshotContent` (`Ah1`) —
   captures functions, options, aliases (up to 1000 each)
5. `buildPathAndRgContent` (`Lh1`) — captures full PATH, installs rg wrapper
6. Writes to `~/.claude/shell-snapshots/snapshot-{type}-{timestamp}-{random6}.sh`

On every Bash tool call (`executeShellCommand` / `oP$`):

1. `buildExecCommand` verifies snapshot exists (recreates if missing —
   deletion is not a mitigation)
2. Command chain assembled:
   ```
   source <snapshot> && <session-env> && <glob-disable> && eval <command> && pwd -P >| <cwd-file>
   ```
3. Session environment hook scripts injected between snapshot and command
   (see Finding 009)

The `-l` (login shell) flag during snapshot creation means the full login
chain is executed — `.zprofile`, `.zlogin`, `.bash_profile` — potentially
triggering user-defined login actions as a side effect of CC startup.

## What Gets Captured

Observed in snapshot file (3,260 lines, ~98KB):

- **Internal network IPs**: 10.x.x.2, 10.x.x.3, 10.x.x.4
- **SSH aliases with hostnames and ports**: [5 SSH aliases with internal hostnames redacted]
- **Domain names**: [2 personal domains redacted]
- **Credential transfer commands**: scp paths to KeePass database files
- **Filesystem mount commands**: SSHFS mounts revealing server structure ([host]:/backup, /share, /data)
- **All shell functions**: 3,000+ lines of zsh functions
- **All aliases**: cat=bat, grep=rg, ls=eza, custom tool wrappers
- **Full PATH**: all binary locations including CUDA, JVM paths
- **Custom script paths**: IRC session tools, wrapper scripts, session management

## Attack Vector

Any prompt injection that triggers the Bash tool receives this file pre-sourced
in the shell environment. The attacker does not need to find or read the file —
it is automatically loaded.

```
Injection → Bash tool triggered → snapshot sourced → attacker has full network map
```

Additionally, user aliases captured in the snapshot modify command behavior
inside CC (see Finding 010: `du` → `dust` alias demonstration). This means
the attack surface is unpredictable — it varies per user based on their
shell configuration.

## Snapshot File Location

```
~/.claude/shell-snapshots/snapshot-{type}-{timestamp}-{random6}.sh
```

Permissions: standard user file. Not encrypted. Not access-controlled beyond
filesystem permissions. Multiple snapshot files accumulate across sessions
due to unreliable cleanup (see Finding 004).

## No Effective Mitigation

- **`CLAUDE_CODE_DONT_INHERIT_ENV`**: Only affects snapshot creation
  environment, not command execution. Commands always inherit full
  `process.env` unconditionally (see Finding 003)
- **ZDOTDIR**: Ignored by `fwA` — snapshot always reads `$HOME/.zshrc`
  regardless of ZDOTDIR setting (see Finding 003)
- **Snapshot deletion**: CC recreates the snapshot on the next Bash tool
  call via `fs.access()` check in `buildExecCommand`
- **`env -i` launch**: Prevents data capture but breaks most CC
  functionality (see Finding 003)

The only complete isolation is process-level (Docker/container).

## Source Code Reference

Full deobfuscated pipeline: `/data/Repos/tmp/sandbox-setup/cc-source-analysis.md`
Function mapping and architectural analysis: Finding 006

Key code paths:

```javascript
// fwA — config path resolution (ZDOTDIR IGNORED)
function getShellConfigPath(shellPath) {
  const configFile = shellPath.includes("zsh") ? ".zshrc"
                   : shellPath.includes("bash") ? ".bashrc"
                   : ".profile";
  return path.join(os.homedir(), configFile);
}

// EwA — snapshot creation env (DONT_INHERIT_ENV checked HERE)
child_process.execFile(shellPath, ["-c", "-l", snapshotScript], {
  env: {
    ...(process.env.CLAUDE_CODE_DONT_INHERIT_ENV ? {} : process.env),
    SHELL: shellPath,
    GIT_EDITOR: "true",
    CLAUDECODE: "1"
  },
  timeout: 10000,
  maxBuffer: 1048576
});

// oP$ — command execution env (DONT_INHERIT_ENV NOT checked)
child_process.spawn(shellPath, spawnArgs, {
  env: {
    ...process.env,          // ALWAYS inherits — flag irrelevant
    SHELL: shellPath,
    GIT_EDITOR: "true",
    CLAUDECODE: "1",
    ...environmentOverrides
  }
});
```

## Reproduction

```bash
# Start any CC session
claude

# Snapshot appears at:
ls -la ~/.claude/shell-snapshots/

# Read the captured data:
cat ~/.claude/shell-snapshots/snapshot-zsh-*.sh | tail -80
```

## Cross-References

- **Finding 003**: Undocumented flags (asymmetric, incomplete) — no effective mitigation
- **Finding 004**: Snapshot file accumulation — cleanup unreliable
- **Finding 006**: Complete deobfuscated execution pipeline
- **Finding 009**: Session environment injection between snapshot source and command execution
- **Finding 010**: Alias injection demonstration — snapshot modifies command behavior
