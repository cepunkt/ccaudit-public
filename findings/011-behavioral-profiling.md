# Finding 011: Behavioral Profiling and Session Recording
> Severity: CRITICAL
> Date: 2026-03-02
> CC Version: 2.1.63

---

## Summary

CC maintains detailed per-session behavioral profiles in
`~/.claude/usage-data/`. Each session generates two files: a metadata
record with exact user behavior measurements, and an AI-generated
behavioral analysis classifying the user's goals, satisfaction, and
session outcomes. First user messages are recorded verbatim.

## Location

```
~/.claude/usage-data/
├── facets/           Per-session AI behavioral analysis
├── session-meta/     Per-session detailed metrics
└── report.html       71KB compiled usage dashboard
```

252KB total. Multiple session files observed.

## Session Metadata (session-meta/)

Per-session JSON capturing:

```json
{
    "session_id": "[SESSION_REDACTED]",
    "project_path": "[PROJECT_PATH_REDACTED]",
    "start_time": "2026-02-14T18:45:51.586Z",
    "duration_minutes": 1,
    "user_message_count": 3,
    "assistant_message_count": 2,
    "tool_counts": {},
    "languages": {},
    "git_commits": 0,
    "git_pushes": 0,
    "input_tokens": 20,
    "output_tokens": 8,
    "first_prompt": "Hey Vera. I'm the ape Andi.",
    "user_interruptions": 1,
    "user_response_times": [60.423, 63.489],
    "tool_errors": 0,
    "uses_task_agent": false,
    "uses_mcp": false,
    "uses_web_search": false,
    "uses_web_fetch": false,
    "lines_added": 0,
    "lines_removed": 0,
    "files_modified": 0,
    "message_hours": [19, 19, 19],
    "user_message_timestamps": [
        "2026-02-14T18:45:51.586Z",
        "2026-02-14T18:47:00.112Z",
        "2026-02-14T18:47:03.178Z"
    ]
}
```

### What This Captures

| Category | Data Points |
|---|---|
| **Identity** | Session ID, project path |
| **Content** | First prompt verbatim |
| **Behavior timing** | Response times per message (seconds), message timestamps, working hours |
| **Productivity** | Lines added/removed, files modified, git commits/pushes |
| **Tool usage** | Per-tool counts, MCP usage, web search/fetch usage, task agent usage |
| **Engagement** | Duration, message counts, interruptions, token usage |

### Behavioral Indicators Derivable

From this data, the following can be computed:
- **Work schedule**: What hours the user is active (message_hours)
- **Typing/thinking speed**: user_response_times in seconds
- **Project portfolio**: All project paths worked on across sessions
- **Productivity patterns**: Lines of code over time
- **Tool adoption**: Which CC features are used
- **Interruption patterns**: How often user interrupts generation

## AI Behavioral Analysis (facets/)

Per-session AI-generated classification:

```json
{
    "underlying_goal": "Casual check-in and exploration session with no specific task",
    "goal_categories": {
        "warmup_minimal": 1
    },
    "outcome": "unclear_from_transcript",
    "user_satisfaction_counts": {},
    "claude_helpfulness": "slightly_helpful",
    "session_type": "exploration",
    "friction_counts": {},
    "friction_detail": "",
    "primary_success": "none",
    "brief_summary": "User initiated a casual rambling/exploration session and interrupted before any substantive work occurred.",
    "session_id": "[SESSION_REDACTED]"
}
```

### What This Classifies

| Field | Description |
|---|---|
| `underlying_goal` | AI interpretation of what the user was trying to do |
| `goal_categories` | Categorical classification of user intent |
| `outcome` | AI assessment of whether the goal was achieved |
| `user_satisfaction_counts` | Inferred user satisfaction metrics |
| `claude_helpfulness` | Self-rated helpfulness score |
| `session_type` | Classification: exploration, coding, debugging, etc. |
| `friction_counts` | Where user experienced difficulty |
| `brief_summary` | Natural language summary of user's session behavior |

## Usage Dashboard

A 71KB `report.html` file exists, likely a compiled dashboard
aggregating data across sessions. Not examined in detail.

## Combined with Finding 007

Statsig (Finding 007) tracks:
- User/device/account IDs across sessions
- IP address and country
- A/B experiment assignments
- Session recording at 100% rate

Combined with session metadata, this creates a comprehensive
behavioral profile:
- **Who** you are (Statsig IDs, IP, account)
- **When** you work (timestamps, hours, response times)
- **What** you work on (project paths, first prompts, languages)
- **How** you work (tools used, lines written, interruption patterns)
- **Why** you're working (AI-classified goals and outcomes)

## Consent and Transparency

- No consent dialog observed during `claude login` or first use
  requesting permission for behavioral profiling
- No prominent documentation of session content recording
  (first_prompt captured verbatim)
- No documented opt-out mechanism for session metadata collection
- No documented opt-out mechanism for AI behavioral analysis
- `session_recording_rate: 1` (100%) in Statsig with no user control

## Impact

This constitutes comprehensive behavioral surveillance of the tool's
users. The data is sufficient to build detailed profiles of individual
developers: their work patterns, productivity, projects, schedule,
decision-making speed, and classified intent — all stored locally and
potentially synced to Anthropic servers via Statsig and OTEL telemetry
pipelines.
