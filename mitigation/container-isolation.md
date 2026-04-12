# Container Isolation

Run Claude Code in a containerized environment to prevent host system exposure.

## Problem

Claude Code captures shell environment, aliases, SSH configs, and other
sensitive data from the host system (see findings 001, 006, 010). Running
on bare metal exposes your entire user environment.

## Solution

Run Claude Code inside a Docker container with a minimal, dedicated user
environment. The container sees only what you explicitly mount.

## Basic Setup

```dockerfile
FROM ubuntu:24.04

# Dedicated user (not your host user)
RUN useradd -m -s /bin/bash workshop

# Minimal tooling
RUN apt-get update && apt-get install -y \
    git curl nodejs npm \
    && rm -rf /var/lib/apt/lists/*

# Install Claude Code as container user
USER workshop
RUN npm install -g @anthropic-ai/claude-code

WORKDIR /workspace
```

## Running

```bash
# Mount only the project directory, nothing else
docker run -it \
    -v /path/to/project:/workspace \
    -e ANTHROPIC_API_KEY \
    claude-workspace \
    claude
```

## What This Prevents

- Shell snapshot captures container's minimal environment, not host
- No access to host SSH configs, aliases, shell history
- No access to host credentials or key files
- Working directory limited to mounted project

## What This Doesn't Prevent

- Telemetry still reaches Anthropic (unless network restricted)
- Project files you mount are still visible
- API key is still transmitted

## Network Restriction (Additional)

For stricter containment, use Docker network restrictions:

```bash
# Create restricted network allowing only API access
docker network create \
    --driver bridge \
    --opt com.docker.network.bridge.enable_ip_masquerade=true \
    claude-restricted

# Run with network restriction + hosts blocking inside container
docker run -it \
    --network claude-restricted \
    -v /path/to/project:/workspace \
    -v /path/to/blocking-hosts:/etc/hosts:ro \
    -e ANTHROPIC_API_KEY \
    claude-workspace \
    claude
```

## Jenkins Integration

For CI/CD use, run Claude Code as Jenkins pipeline step inside container:

```groovy
pipeline {
    agent {
        docker {
            image 'claude-workspace'
            args '-v ${WORKSPACE}:/workspace'
        }
    }
    stages {
        stage('Claude Task') {
            steps {
                withCredentials([string(credentialsId: 'anthropic-api-key', variable: 'ANTHROPIC_API_KEY')]) {
                    sh 'claude --print "Review this codebase"'
                }
            }
        }
    }
}
```

## Trade-offs

Container isolation adds friction but prevents the most concerning data
exposure. Shell snapshots become meaningless when the shell is a minimal
container environment with no personal data.

The model still sees your project files. Containment is about limiting
collateral exposure, not hiding the work itself.
