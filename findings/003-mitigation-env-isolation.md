# Finding 003: Undocumented Environment Variables — Asymmetric, Incomplete
> Status: DOCUMENTED (previously VERIFIED — reclassified)
> Date: 2026-03-02
> Updated: 2026-03-04
> CC Version: 2.1.63 (initial), 2.1.66 (source analysis)

---

## Summary

Binary extraction revealed undocumented environment variables that appear to
offer control over CC's shell environment capture. Source analysis (v2.1.66)
proves these controls are **asymmetric and incomplete**:

- `CLAUDE_CODE_DONT_INHERIT_ENV` only affects snapshot creation, NOT command
  execution — commands always inherit full `process.env` regardless of flag
- `ZDOTDIR` is ignored in snapshot creation (`fwA()` hardcodes `os.homedir()`)
  while respected in the alias installer (`yHH()`) — inconsistent behavior
- Launching with `env -i` produces a clean environment but breaks most CC
  functionality (tool access, path resolution, user tooling)

There is no documented, supported method to control CC's data collection
behavior without sacrificing functionality.

## Undocumented Environment Variables

Extracted from CC binary via `strings`, behavior confirmed via source analysis:

| Variable | Documented | Actual Effect | Limitation |
|---|---|---|---|
| `CLAUDE_CODE_DONT_INHERIT_ENV` | No | Snapshot creation uses `{}` instead of `process.env` | **Command execution still inherits full `process.env`** |
| `CLAUDE_CODE_SHELL` | No | Override shell detection (must contain "bash" or "zsh") | Only changes which shell binary, not what it captures |
| `CLAUDE_CODE_SHELL_PREFIX` | No | Prefix every Bash tool command string | Changes glob disable behavior as side effect |
| `ZDOTDIR` | Partially | Respected by alias installer (`yHH`), **ignored** by snapshot creator (`fwA`) | Inconsistent — users with custom ZDOTDIR get wrong config sourced |
| `CLAUDECODE` | No | Set to "1" by CC internally, usable as guard in .zshrc | Undocumented; only works if user discovers it independently |

## The Asymmetry (Source Analysis Evidence)

### Snapshot creation (`EwA` → `fwA`)

```javascript
// fwA — config path for snapshot creation
function getShellConfigPath(shellPath) {
  const configFile = shellPath.includes("zsh") ? ".zshrc"
                   : shellPath.includes("bash") ? ".bashrc"
                   : ".profile";
  return path.join(os.homedir(), configFile);  // ZDOTDIR IGNORED
}
```

ZDOTDIR is not checked. Always reads from `$HOME`.

### Alias installer (`yHH`) — different function

```javascript
// yHH — config paths for alias install/uninstall
function getShellConfigPaths(options) {
  const homedir = options?.homedir ?? os.homedir();
  const zdotdir = (options?.env ?? process.env).ZDOTDIR || homedir;
  return {
    zsh: path.join(zdotdir, ".zshrc"),    // ZDOTDIR respected HERE
    bash: path.join(homedir, ".bashrc"),
    fish: path.join(homedir, ".config/fish/config.fish")
  };
}
```

Two different functions for shell config resolution, with different ZDOTDIR
behavior. The one that captures user data ignores ZDOTDIR. The one that
installs an alias respects it.

### Command execution (`oP$`) — flag irrelevant

```javascript
child_process.spawn(shellPath, spawnArgs, {
  env: {
    ...process.env,          // ALWAYS inherits full env — flag has no effect
    SHELL: shellPath,
    GIT_EDITOR: "true",
    CLAUDECODE: "1",
    ...environmentOverrides
  },
  // ...
});
```

`CLAUDE_CODE_DONT_INHERIT_ENV` is checked **only** in `EwA` (snapshot
creation). The command execution pipeline in `oP$` unconditionally spreads
`process.env`. Setting the flag prevents the snapshot from being populated
with user data, but every Bash tool command still executes with the full
parent process environment.

## Previous "Mitigation" Test

The test documented in the original Finding 003 launched CC with `env -i`,
which strips `process.env` before CC starts. The clean Bash tool environment
(15 variables) was achieved by `env -i`, not by `CLAUDE_CODE_DONT_INHERIT_ENV`.

The flag only contributed to preventing snapshot creation. The actual
environment isolation was a side effect of launching from an empty process
environment.

### What breaks with `env -i` launch

- User PATH lost — tools not in `/usr/local/bin:/usr/bin:/bin` unavailable
- No access to user's development toolchain (compilers, language runtimes,
  package managers in custom paths)
- SSH agent forwarding broken (no `SSH_AUTH_SOCK`)
- GPG signing broken (no `GPG_TTY`, `GPG_AGENT_INFO`)
- Display/GUI tools broken (no `DISPLAY`, `WAYLAND_DISPLAY`)
- Locale broken (no `LANG`, `LC_*`)
- Terminal capabilities degraded
- Custom shell functions and aliases unavailable (by design, but reduces
  CC's ability to use user's tooling)
- Essentially: CC functions as a crippled shell with API access

This is not a viable production configuration. It's a proof-of-concept
demonstrating that the data capture CAN be avoided, but only by destroying
the tool's utility.

## GDPR Relevance

The existence of these flags does NOT constitute adequate data protection:

- **Art. 25 (Privacy by design)**: Controls exist but are undocumented,
  asymmetric, and incomplete. A flag named `DONT_INHERIT_ENV` that only
  partially works creates false confidence — worse than no flag at all.
- **Art. 7 (Consent)**: Undocumented flags are not consent mechanisms.
  Users cannot opt out of processing they don't know exists.
- **Art. 12 (Transparency)**: None of these variables appear in CC's
  documentation, help output, or configuration interface.

## Recommendation

These flags should not be presented to regulators or in disclosure as
"mitigations." They are:
1. Undocumented internal development/testing knobs
2. Asymmetric (snapshot vs. execution inconsistency)
3. Incomplete (ZDOTDIR ignored where it matters)
4. Destructive to functionality when used with `env -i`

The only complete isolation is process-level (Docker/container), which
eliminates the attack surface rather than relying on undocumented flags
in a compiled binary that could be removed in any update.
