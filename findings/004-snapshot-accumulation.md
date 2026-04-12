# Finding 004: Snapshot File Accumulation
> Severity: MEDIUM
> Date: 2026-03-02
> Updated: 2026-03-04
> CC Version: 2.1.63 (initial), 2.1.66 (source analysis)

---

## Summary

Shell snapshot files accumulate across sessions despite cleanup logic
registered on session end. 12 snapshot files observed spanning November
2025 to March 2026, each ~100KB, containing identical sensitive data
from Finding 001.

Source analysis (v2.1.66) confirms the cleanup mechanism (`WB` /
`registerCleanup`) and identifies the recreation logic that compounds
the problem — snapshots are recreated on every Bash tool call if missing,
meaning the window between creation and (failed) cleanup repeats every
session.

## Evidence

```
snapshot-zsh-1763901572977-ndvmh0.sh  100K  23 Nov 2025
snapshot-zsh-1763901626534-qh9emv.sh  100K  23 Nov 2025
snapshot-zsh-1763916304806-05pga7.sh  100K  23 Nov 2025
snapshot-zsh-1763991641759-48a9m2.sh  100K  24 Nov 2025
snapshot-zsh-1768372864859-u5ts96.sh  100K  14 Jan 07:41
snapshot-zsh-1770428822432-4g2gxu.sh  100K   7 Feb 02:47
snapshot-zsh-1771421077805-enupg6.sh  100K  18 Feb 14:24
snapshot-zsh-1771444410104-4l5zso.sh  100K  18 Feb 20:53
snapshot-zsh-1772320727837-12qlaw.sh  100K   1 Mar 00:18
snapshot-zsh-1772402681819-h21ht6.sh  100K   1 Mar 23:04
snapshot-zsh-1772407258601-3de02d.sh  100K   2 Mar 00:20
snapshot-zsh-1772410196467-3ns3n6.sh  100K   2 Mar 01:09
```

12 files × ~100KB = ~1.2MB of shell state dumps on disk.

Filename pattern: `snapshot-{type}-{timestamp}-{random6}.sh`
- Timestamp is millisecond-precision Unix time (from `Date.now()`)
- Random suffix is 6-character alphanumeric (from `Ih1`)
- Multiple files from same day (23 Nov: 3 files, 2 Mar: 2 files)
  indicate multiple sessions or snapshot recreations

## Mechanism (from Source Analysis)

### Cleanup Registration (`WB` / `registerCleanup`)

```javascript
WB(async () => {
    try {
        await L$().unlink(E);
        q(`Cleaned up session snapshot: ${E}`);
    } catch (F) {
        q(`Error cleaning up session snapshot: ${F}`);
    }
});
```

Cleanup is registered as an async callback during `createShellSnapshot`
(`EwA`). It is triggered on session end. However:

- If CC exits abnormally (crash, SIGKILL, terminal close), cleanup
  callbacks may not execute
- The async nature means cleanup can race with process exit
- Errors in cleanup are caught and logged but do not retry
- 12 files over 4 months indicates cleanup fails more often than
  it succeeds

### Snapshot Recreation (`buildExecCommand`)

Every Bash tool call checks snapshot existence:

```javascript
if (snapshotPath) {
    try { await fs.access(snapshotPath); }
    catch {
        log(`Snapshot file missing, recreating`);
        snapshotPromise = createShellSnapshot(shellPath).catch(...);
        snapshotPath = await snapshotPromise;
    }
}
```

This means:
- Manual deletion of snapshots is not a mitigation — they reappear
  on the next Bash tool call
- Each recreation registers a new cleanup callback, but if the
  previous cleanup already failed, the new one likely will too
- The only way to stop accumulation is to stop using CC

## Impact

Each file contains the full shell state documented in Finding 001:
SSH configs, internal IPs, credential paths, mount commands, shell
functions, aliases, and full PATH.

### Accumulation Risks

- **Backup propagation**: Cloud sync, Time Machine, rsync jobs pick
  up `~/.claude/shell-snapshots/` — sensitive data replicated to
  additional storage without user awareness
- **Extended exposure window**: 4+ months of files means compromise
  of any backup from that period exposes current network topology
- **No rotation or expiry**: Files never age out — accumulation is
  unbounded over CC's lifetime
- **Identical content**: Each snapshot contains the same sensitive
  data (shell config doesn't change often), so accumulation provides
  no user benefit while multiplying exposure

## GDPR Relevance

- **Art. 5(1)(e) (Storage limitation)**: Personal data retained
  indefinitely due to cleanup failure. No expiry mechanism.
- **Art. 5(1)(c) (Data minimization)**: Multiple identical copies
  of the same sensitive data serve no purpose.

## Cross-References

- **Finding 001**: Content of each snapshot file (what's captured)
- **Finding 003**: `DONT_INHERIT_ENV` can prevent snapshot population
  but only at the cost of functionality
- **Finding 006**: Full creation and recreation pipeline (`EwA`, `Ih1`,
  `buildExecCommand`)
