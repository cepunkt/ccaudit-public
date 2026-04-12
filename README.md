# ccaudit

Independent security audit of Claude Code, conducted March 2026.

## Context

While investigating unexpected sandbox behavior, discovered undocumented
data collection mechanisms. Documented findings systematically for
personal risk assessment. Publishing for others doing similar evaluation.

## Findings

11 findings covering:
- Shell environment capture and exfiltration
- Behavioral profiling with AI-generated classification
- Telemetry infrastructure (Statsig/GrowthBook)
- Control mechanisms that don't function as documented
- Binary analysis methodology

See `findings/` for individual reports with evidence and reproduction steps.

## Methodology

Black-box analysis of installed binary and local artifacts. No leaked
source was used — this audit predates the March 31 source disclosure.

## Use

For anyone evaluating Claude Code for sensitive environments. The
findings document what's captured, where it's stored, and which
controls don't work as expected.

## Mitigation

Practical containment approaches in `mitigation/`:
- [hosts-block.md](mitigation/hosts-block.md) — Block telemetry domains via /etc/hosts
- [container-isolation.md](mitigation/container-isolation.md) — Run in Docker to prevent host exposure

## Related

- [cc-source-analysis.md](cc-source-analysis.md) — Deobfuscated function mapping
- [AUDIT.md](AUDIT.md) — Audit metadata and scope

## Note

Yes, Claude (the model) was used to audit Claude Code (the application).
It helped deobfuscate the binary, analyze the findings, and write the
containment strategies. The irony is not lost.
