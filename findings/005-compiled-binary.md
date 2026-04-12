# Finding 005: Compiled Binary Obfuscation
> Severity: LOW (auditability concern)
> Date: 2026-03-02
> CC Version: 2.1.63

---

## Summary

Claude Code is distributed as a compiled ELF binary, not as readable
JavaScript/TypeScript source. This prevents standard source code auditing
and requires `strings` extraction and pattern matching to understand
internal mechanisms.

## Evidence

```
$ file /home/[USER]/.local/share/claude/versions/2.1.63
ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked,
interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 3.2.0,
BuildID[sha1]=2546f7d7559cddeb56ec7a0def3527ac92cefe53, not stripped
```

Installed via symlink:
```
/home/[USER]/.local/bin/claude → /home/[USER]/.local/share/claude/versions/2.1.63
```

## Analysis

The binary contains minified/bundled JavaScript source visible via
`strings`, indicating it's a compiled Node.js application (likely
packaged with pkg, nexe, or similar). Variable names are mangled
(single letters: H, $, A, L) but string literals, log messages, and
env var names survive minification.

Key mechanisms discovered via `strings` extraction:
- Shell snapshot creation flow
- `CLAUDE_CODE_DONT_INHERIT_ENV` kill switch
- `CLAUDE_CODE_SHELL` override
- Bash tool spawn environment
- Shell detection priority logic
- Snapshot cleanup registration

## Impact

Users cannot audit the tool's behavior through normal source reading.
All findings in this audit required binary forensics (`strings`, pattern
matching) rather than straightforward code review. Undocumented behavior
can only be discovered through empirical testing or reverse engineering.

The npm package `@anthropic-ai/claude-code` installs this binary rather
than inspectable source, despite CC being described as a Node.js tool.
