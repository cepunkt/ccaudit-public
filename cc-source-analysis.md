# Claude Code Source Analysis: Shell Snapshot & Bash Tool Execution Pipeline

> Version analyzed: 2.1.66 (build 2026-03-04T00:19:14Z)
> Binary: `/home/[USER]/.local/share/claude/versions/2.1.66` (ELF 64-bit SEA executable, 237MB)
> Analysis date: 2026-03-04
> Methodology: `strings` extraction from compiled binary, byte-offset reading for complete function bodies

---

## 1. Shell Detection & Selection

### Function: `Mh1()` (async -- shell resolver)

Determines which shell binary CC uses for all Bash tool invocations and snapshot creation.

**Resolution order:**

1. Check `CLAUDE_CODE_SHELL` env var. If set and contains "bash" or "zsh" AND passes executable check (`GwA`), use it.
2. If `CLAUDE_CODE_SHELL` is set but invalid, log warning and fall through to detection.
3. Read `process.env.SHELL` (the user's login shell).
4. Detect if user shell is bash or zsh.
5. Run `which`-equivalent (`lW`) for both `zsh` and `bash`.
6. Build candidate list from standard paths: `/bin`, `/usr/bin`, `/usr/local/bin`, `/opt/homebrew/bin`.
7. If user has bash: prefer `["bash", "zsh"]` ordering; otherwise `["zsh", "bash"]`.
8. Prepend found paths from `which`, prepend user's `$SHELL` if valid.
9. Return first candidate that passes `GwA()` executable check.
10. If nothing found, throw fatal error.

```javascript
// Deobfuscated Mh1 -- shell detection
async function detectShell() {
  const shellOverride = process.env.CLAUDE_CODE_SHELL;
  if (shellOverride) {
    if ((shellOverride.includes("bash") || shellOverride.includes("zsh"))
        && isExecutable(shellOverride)) {
      log(`Using shell override: ${shellOverride}`);
      return shellOverride;
    } else {
      log(`CLAUDE_CODE_SHELL="${shellOverride}" is not a valid bash/zsh path, falling back`);
    }
  }

  const userShell = process.env.SHELL;
  const isValidShell = userShell && (userShell.includes("bash") || userShell.includes("zsh"));
  const isBash = userShell?.includes("bash");

  const [zshPath, bashPath] = await Promise.all([which("zsh"), which("bash")]);
  const searchPaths = ["/bin", "/usr/bin", "/usr/local/bin", "/opt/homebrew/bin"];
  const candidates = (isBash ? ["bash", "zsh"] : ["zsh", "bash"])
    .flatMap(shell => searchPaths.map(dir => `${dir}/${shell}`));

  if (isBash) {
    if (bashPath) candidates.unshift(bashPath);
    if (zshPath) candidates.push(zshPath);
  } else {
    if (zshPath) candidates.unshift(zshPath);
    if (bashPath) candidates.push(bashPath);
  }
  if (isValidShell && isExecutable(userShell)) candidates.unshift(userShell);

  const selected = candidates.find(c => c && isExecutable(c));
  if (!selected) throw Error("No suitable shell found...");
  return selected;
}
```

### Function: `GwA(path)` (executable check)

Tests if a shell binary is executable:
1. Try `fs.accessSync(path, X_OK)` -- checks filesystem execute permission.
2. If that fails, try `execFileSync(path, ["--version"], {timeout: 1000})` as fallback.

### ZDOTDIR Handling -- Critical Finding

There are **two different** config path resolution functions for different purposes:

#### `fwA(shellPath)` -- used for **snapshot creation**

```javascript
function getShellConfigPath(shellPath) {
  const configFile = shellPath.includes("zsh") ? ".zshrc"
                   : shellPath.includes("bash") ? ".bashrc"
                   : ".profile";
  return path.join(os.homedir(), configFile);
}
```

**ZDOTDIR is NOT respected.** Always uses `os.homedir()`. If a user has `ZDOTDIR` set to a custom directory, snapshot creation will look for `.zshrc` in `$HOME`, not `$ZDOTDIR`.

#### `yHH(options)` -- used for **alias management** (install/uninstall only)

```javascript
function getShellConfigPaths(options) {
  const homedir = options?.homedir ?? os.homedir();
  const zdotdir = (options?.env ?? process.env).ZDOTDIR || homedir;
  return {
    zsh: path.join(zdotdir, ".zshrc"),    // ZDOTDIR respected here
    bash: path.join(homedir, ".bashrc"),
    fish: path.join(homedir, ".config/fish/config.fish")
  };
}
```

This function DOES respect ZDOTDIR, but is only used for the alias install/uninstall feature, NOT for snapshot creation.

---

## 2. Shell Snapshot Creation

### Function: `EwA(shellPath)` (async -- main snapshot creator)

**Process:**

1. Determine shell type: `"zsh"`, `"bash"`, or `"sh"` based on path string matching.
2. Call `fwA(shellPath)` to get config file path (`.zshrc` / `.bashrc` / `.profile`).
3. Check if config file exists via `kB(path)` (stat check).
4. Generate unique snapshot filename: `snapshot-{type}-{timestamp}-{random6}.sh` in `{claudeHome}/shell-snapshots/`.
5. Build the snapshot script via `Ih1(shellPath, snapshotPath, configExists)`.
6. Execute the snapshot script via `child_process.execFile()`.
7. On success, register cleanup callback (delete snapshot on session exit).
8. Return the snapshot file path (or `undefined` on failure).

**Execution environment for snapshot creation:**

```javascript
child_process.execFile(shellPath, ["-c", "-l", snapshotScript], {
  env: {
    ...(process.env.CLAUDE_CODE_DONT_INHERIT_ENV ? {} : process.env),
    SHELL: shellPath,
    GIT_EDITOR: "true",
    CLAUDECODE: "1"
  },
  timeout: 10000,       // 10 second timeout
  maxBuffer: 1048576,   // 1MB max output
  encoding: "utf8"
});
```

Key behaviors:
- Shell is invoked with `-c -l` flags (command mode + login shell).
- `CLAUDE_CODE_DONT_INHERIT_ENV`: If truthy, the snapshot shell starts with an **empty environment** (plus the three explicit vars). If falsy (default), the full `process.env` is spread in.
- `CLAUDECODE=1` is always set.
- `GIT_EDITOR=true` prevents interactive git editor prompts.
- The `-l` flag means the shell will source its login profiles (`.zprofile`, `.zlogin`, etc.) BEFORE the script runs.

### Function: `Ih1(shellPath, snapshotPath, configExists)` -- snapshot script builder

Generates the shell script executed to create the snapshot file:

```bash
SNAPSHOT_FILE='<escaped-snapshot-path>'
source "<config-file-path>" < /dev/null    # OR "# No user config file to source"

# First, create/clear the snapshot file
echo "# Snapshot file" >| "$SNAPSHOT_FILE"

# Unalias all to avoid conflicts
echo "# Unset all aliases to avoid conflicts with functions" >> "$SNAPSHOT_FILE"
echo "unalias -a 2>/dev/null || true" >> "$SNAPSHOT_FILE"

# === Content from Ah1() -- functions, options ===
# === Content from Lh1() -- rg function/alias, PATH ===

if [ ! -f "$SNAPSHOT_FILE" ]; then
  echo "Error: Snapshot file was not created at $SNAPSHOT_FILE" >&2
  exit 1
fi
```

### Function: `Ah1(configPath)` -- config-specific snapshot content builder

**For zsh (`.zshrc`):**

```bash
echo "# Functions" >> "$SNAPSHOT_FILE"
typeset -f > /dev/null 2>&1
typeset +f | grep -vE '^_[^_]' | while read func; do
  typeset -f "$func" >> "$SNAPSHOT_FILE"
done

echo "# Shell Options" >> "$SNAPSHOT_FILE"
setopt | sed 's/^/setopt /' | head -n 1000 >> "$SNAPSHOT_FILE"
```

**For bash (`.bashrc`):**

```bash
echo "# Functions" >> "$SNAPSHOT_FILE"
declare -f > /dev/null 2>&1
declare -F | cut -d' ' -f3 | grep -vE '^_[^_]' | while read func; do
  encoded_func=$(declare -f "$func" | base64)
  echo "eval \"$(echo '$encoded_func' | base64 -d)\" > /dev/null 2>&1" >> "$SNAPSHOT_FILE"
done

echo "# Shell Options" >> "$SNAPSHOT_FILE"
shopt -p | head -n 1000 >> "$SNAPSHOT_FILE"
set -o | grep "on" | awk '{print "set -o " $1}' | head -n 1000 >> "$SNAPSHOT_FILE"
echo "shopt -s expand_aliases" >> "$SNAPSHOT_FILE"
```

**Common suffix (both shells):**

```bash
echo "# Aliases" >> "$SNAPSHOT_FILE"
if [[ "$OSTYPE" == "msys" ]] || [[ "$OSTYPE" == "cygwin" ]]; then
  alias | grep -v "='winpty " | sed 's/^alias //g' | sed 's/^/alias -- /' | head -n 1000 >> "$SNAPSHOT_FILE"
else
  alias | sed 's/^alias //g' | sed 's/^/alias -- /' | head -n 1000 >> "$SNAPSHOT_FILE"
fi
```

### Function: `Lh1()` -- PATH and rg setup

Appends to the snapshot:
1. **Ripgrep check**: Conditional that checks if `rg` is available (after unaliasing). If not, writes either a shell function wrapping CC's bundled ripgrep, or an alias.
2. **PATH export**: `echo "export PATH=<escaped-current-PATH>" >> "$SNAPSHOT_FILE"`

### Resulting snapshot file structure

```bash
# Snapshot file
# Unset all aliases to avoid conflicts with functions
unalias -a 2>/dev/null || true
# Functions
<user function definitions>
# Shell Options
<setopt/shopt commands>
# Aliases
alias -- <alias definitions>
# Check for rg availability
if ! (unalias rg 2>/dev/null; command -v rg) >/dev/null 2>&1; then
  <rg function or alias>
fi
export PATH=<captured PATH>
```

---

## 3. Bash Tool Execution Pipeline

### Function: `oP$()` -- main execution entry

#### Step-by-step:

**Step 1:** Shell provider retrieved (cached singleton via memoized `Gh1`).

**Step 2:** `provider.buildExecCommand(command, options)` called:

```javascript
async buildExecCommand(userCommand, options) {
  // Await snapshot, recreate if missing
  let snapshotPath = await snapshotPromise;
  if (snapshotPath) {
    try { await fs.access(snapshotPath); }
    catch {
      log(`Snapshot file missing, recreating`);
      snapshotPromise = createShellSnapshot(shellPath).catch(...);
      snapshotPath = await snapshotPromise;
    }
  }

  // Build command chain
  const chain = [];
  if (snapshotPath)     chain.push(`source ${shellQuote([snapshotPath])}`);
  const sessionEnv = await getSessionEnvironment();  // UII()
  if (sessionEnv)       chain.push(sessionEnv);
  const globDisable = getGlobDisableCommand(shellPath);
  if (globDisable)      chain.push(globDisable);
  chain.push(`eval ${quotedCommand}`);
  chain.push(`pwd -P >| ${cwdFilePath}`);

  let commandString = chain.join(" && ");
  if (process.env.CLAUDE_CODE_SHELL_PREFIX)
    commandString = applyShellPrefix(process.env.CLAUDE_CODE_SHELL_PREFIX, commandString);
  return { commandString, cwdFilePath };
}
```

**Step 3:** Spawn arguments determined:
- With snapshot: `["-c", commandString]` (no `-l` flag)
- Without snapshot: `["-c", "-l", commandString]` (login shell fallback)

**Step 4:** Process spawned:

```javascript
child_process.spawn(shellPath, spawnArgs, {
  env: {
    ...process.env,          // Always inherit full env
    SHELL: shellPath,
    GIT_EDITOR: "true",
    CLAUDECODE: "1",
    ...environmentOverrides  // sandbox, session env map
  },
  cwd: currentWorkingDirectory,
  stdio: ["pipe", outputFd, outputFd],
  detached: true
});
```

**Step 5:** On exit, CWD file read and internal tracker updated.

---

## 4. Session Environment Mechanism

### Function: `UII()` -- session environment loader

Loads shell scripts injected into every Bash tool command chain.

**Sources (in order):**
1. `CLAUDE_ENV_FILE` env var: points to a file, contents read as shell script.
2. Hook files from `{claudeHome}/session-env/{sessionId}/`:
   - Files matching `(setup|sessionstart)-hook-{number}.sh`
   - Sorted: `setup` hooks first, then `sessionstart`, by number ascending.

Scripts are concatenated with newlines and cached. Cache invalidated by `GII()`.

---

## 5. Snapshot Recreation Logic

Inside `buildExecCommand`: every Bash tool call checks `fs.access()` on the snapshot file. If missing, `EwA()` is re-triggered. The check is per-command, not continuous.

Session cleanup registered via `WB()` deletes snapshot on exit.

---

## 6. Environment Variables Reference

### Shell & Execution Control

| Variable | Type | Default | Effect |
|---|---|---|---|
| `CLAUDECODE` | Set by CC | `"1"` | Marker for Claude Code execution context. Set in both snapshot and command env. |
| `CLAUDE_CODE_SHELL` | User-set | unset | Override shell binary. Must contain "bash"/"zsh" and be executable. |
| `CLAUDE_CODE_SHELL_PREFIX` | User-set | unset | Wraps entire command chain. Changes glob disable to shell-agnostic form. |
| `CLAUDE_CODE_DONT_INHERIT_ENV` | User-set | unset | **Only affects snapshot creation.** Empty env for snapshot shell. Does NOT affect command execution. |
| `CLAUDE_ENV_FILE` | User-set | unset | Shell script sourced in every command chain, after snapshot, before user command. |
| `GIT_EDITOR` | Set by CC | `"true"` | Prevents interactive git editors. |
| `CLAUDE_CODE_TMPDIR` | Set by CC | from `/tmp` | Sandbox temp directory. |

### Sandbox & Security

| Variable | Effect |
|---|---|
| `CLAUDE_CODE_FORCE_SANDBOX` | Force sandbox for all Bash commands. |
| `CLAUDE_CODE_BUBBLEWRAP` | Use bubblewrap for sandboxing. |
| `CLAUDE_CODE_BASH_SANDBOX_SHOW_INDICATOR` | Visual indicator in sandbox mode. |
| `CLAUDE_CODE_DISABLE_COMMAND_INJECTION_CHECK` | Disable injection checks. |

### Model & Context

| Variable | Effect |
|---|---|
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | Limit output tokens. |
| `CLAUDE_CODE_DISABLE_THINKING` | Disable extended thinking. |
| `CLAUDE_CODE_EFFORT_LEVEL` | Control reasoning effort. |
| `CLAUDE_CODE_SUBAGENT_MODEL` | Override subagent model. |
| `CLAUDE_CODE_BLOCKING_LIMIT_OVERRIDE` | Override token blocking limit. |

### Telemetry

| Variable | Effect |
|---|---|
| `CLAUDE_CODE_ENABLE_TELEMETRY` | Enable telemetry. |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | Disable non-essential traffic. |

---

## 7. Complete Execution Pipeline

### Bash tool call sequence:

```
 1. Model generates Bash tool call
 2. oP$(command, abortSignal, "bash", timeout, ...) called
 3. Shell provider retrieved (cached singleton)
 4. buildExecCommand(command, options):
    4a. Await snapshot promise
    4b. fs.access() check -- recreate if missing
    4c. Determine stdin redirect needs
    4d. Quote command for eval
    4e. Build chain:
        [0] source <snapshot>
        [1] <session-env-script>
        [2] <glob-disable>
        [3] eval <quoted-command>
        [4] pwd -P >| <cwd-file>
    4f. Join with " && "
    4g. Apply SHELL_PREFIX if set
 5. Spawn args: ["-c", cmd] or ["-c", "-l", cmd]
 6. Environment overrides computed
 7. Sandbox wrapping if enabled
 8. child_process.spawn() with full env
 9. Process runs, output to file descriptor
10. Exit: read CWD file, update tracker
11. Return {code, stdout, stderr, interrupted, ...}
```

### Snapshot creation sequence:

```
 1. detectShell() finds shell binary
 2. createBashProvider() starts createShellSnapshot()
 3. Determine shell type from path
 4. getShellConfigPath() -> $HOME/.zshrc or $HOME/.bashrc
 5. Check config file exists
 6. Generate snapshot-{type}-{ts}-{rand}.sh filename
 7. Build script: source config, capture functions/options/aliases/PATH
 8. Execute: shell -c -l <script> with env
 9. Verify snapshot file exists
10. Register cleanup
11. Return path or undefined
```

---

## 8. Known Behaviors & Mitigations

### 8.1 ZDOTDIR Not Respected in Snapshot Creation
`fwA()` always uses `os.homedir()`. Custom ZDOTDIR users miss their `.zshrc`.
**Workaround:** Symlink or use `CLAUDE_ENV_FILE`.

### 8.2 DONT_INHERIT_ENV Asymmetry
Only affects snapshot creation env, not command execution env. Commands always inherit full `process.env`.

### 8.3 User Aliases Captured
Up to 1000 aliases captured and replayed. Problematic aliases (e.g., `alias find='...'`) will affect CC commands.
**Mitigation:** Guard alias sourcing with `[[ -z "$CLAUDECODE" ]]` check in shell config.

### 8.4 Login Flag Behavior
- Snapshot creation: `-l` always used (login shell).
- Command with snapshot: `-l` omitted (snapshot replaces login init).
- Command without snapshot: `-l` used (fallback).

### 8.5 Session Environment Injection
`CLAUDE_ENV_FILE` and hook files execute arbitrary shell code in every command. Hook files auto-loaded from `{claudeHome}/session-env/{sessionId}/`.

### 8.6 SHELL_PREFIX
Wraps entire chain. Splits on last ` -` to separate binary from flags. Changes glob disable to shell-agnostic form when active.

### 8.7 Stdin Redirect
Commands get `< /dev/null` appended unless they contain heredocs or explicit input redirects. For pipes, redirect placed before first `|`.

### 8.8 Extended Glob Disable
`shopt -u extglob` (bash) or `setopt NO_EXTENDED_GLOB` (zsh) injected after session env, before eval.

### 8.9 CWD Persistence
`pwd -P >| <tempfile>` after each command. CC reads and updates internal tracker.

### 8.10 Timeouts
- Command: 30 minutes default (`Eh1 = 1800000`).
- Snapshot creation: 10 seconds (`reI = 1e4`).

---

## Appendix: Function Name Mapping

| Obfuscated | Purpose |
|---|---|
| `EwA` | `createShellSnapshot` |
| `fwA` | `getShellConfigPath` (NO ZDOTDIR) |
| `Ah1` | `buildConfigSnapshotContent` |
| `Ih1` | `buildSnapshotScript` |
| `Lh1` | `buildPathAndRgContent` |
| `$h1` | `buildRgWrapper` |
| `Mh1` | `detectShell` |
| `Gh1` | `initShellProvider` |
| `LHD` | `createBashProvider` |
| `Bh1` | `getGlobDisableCommand` |
| `lG$` | `applyShellPrefix` |
| `oP$` | `executeShellCommand` |
| `UII` | `getSessionEnvironment` |
| `EII` | `getSessionEnvDir` |
| `GII` | `invalidateSessionEnvCache` |
| `GwA` | `isExecutable` |
| `yHH` | `getShellConfigPaths` (ZDOTDIR, installer only) |
| `peI` | `quoteCommand` |
| `deI` | `needsStdinRedirect` |
| `ieI` | `quotePipedCommand` |
| `EL` | `getClaudeHome` |
| `k$` | `getSessionId` |
| `XD` | `shellQuote` |
| `WB` | `registerCleanup` |
| `teI` | `getSessionEnvMap` |
| `Dh1` | Session env Map instance |
| `eeI` | `getTmuxSocket` (returns null) |
| `pI$` | `getCurrentWorkingDirectory` |
| `wtH` | `setCurrentWorkingDirectory` |
| `VA` | Memoization wrapper |
| `kB` | `fileExists` |
| `nA` | `getPlatform` |
