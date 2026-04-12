# Hosts File Blocking

Lazy but effective mitigation for telemetry endpoints. Add to `/etc/hosts`.

## Telemetry Domains

```
# Claude Code telemetry blocking
0.0.0.0 statsig.com
0.0.0.0 api.statsig.com
0.0.0.0 www.statsig.com
0.0.0.0 featuregates.org
0.0.0.0 api.featuregates.org
0.0.0.0 growthbook.io
0.0.0.0 cdn.growthbook.io
0.0.0.0 api.growthbook.io
0.0.0.0 sentry.dev
0.0.0.0 mcp.sentry.dev
0.0.0.0 sentry.io
0.0.0.0 ingest.sentry.io
0.0.0.0 metrics.anthropic.com
0.0.0.0 beacon.claude-ai.ant.dev
0.0.0.0 beacon.claude-ai.staging.ant.dev
```

## Additional Analytics (Datadog, Segment)

```
0.0.0.0 datadoghq.com
0.0.0.0 www.datadoghq.com
0.0.0.0 api.datadoghq.com
0.0.0.0 agent.datadoghq.com
0.0.0.0 logs.datadoghq.com
0.0.0.0 trace.agent.datadoghq.com
0.0.0.0 apm.datadoghq.com
0.0.0.0 datadoghq.eu
0.0.0.0 us3.datadoghq.com
0.0.0.0 us5.datadoghq.com
0.0.0.0 ap1.datadoghq.com
0.0.0.0 ddog-gov.com
0.0.0.0 segment.io
0.0.0.0 api.segment.io
0.0.0.0 cdn.segment.io
0.0.0.0 cdn.segment.com
```

## Limitations

- Does not block API telemetry (same domain as functionality)
- Does not prevent local data collection
- Does not prevent shell snapshot capture

This is defense in depth, not complete containment. See `container-isolation.md`
for stronger isolation.
