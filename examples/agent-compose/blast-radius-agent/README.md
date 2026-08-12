# Blast Radius Agent example

Languages: English | [中文](README.zh-CN.md)

This example defines a single Docker-backed agent that answers a focused
engineering question: what could a proposed change affect?

The agent is intentionally narrower than a general PR reviewer. It maps likely
impact across code, tests, docs, and deployment paths before implementation or
merge. The `octobus_servers` and qualified `capset_ids` entries show how the
same agent can be granted project-scoped OctoBus capabilities without relying
on a daemon-wide global gateway.

## Prerequisites

- The `agent-compose` daemon is running.
- Docker is required only when starting a real agent sandbox.
- `agent-compose-guest:latest` exists locally before a real run.
- A real model run requires working Codex credentials or API access.
- OctoBus is optional for validation; replace the placeholder server before
  asking the agent to use real capabilities.

Build the guest image from the repository root if needed:

```bash
task image:agent-compose-guest
```

Check the daemon before continuing:

```bash
agent-compose status
```

When working from the source tree, replace `agent-compose` with
`go run ./cmd/agent-compose`.

## Compose file

```yaml
name: blast-radius-agent

workspaces:
  current:
    provider: file
    path: .

octobus_servers:
  workbench:
    url: https://octobus.example

agents:
  blast-radius:
    display_name: Blast Radius Agent
    provider: codex
    image: agent-compose-guest:latest
    driver:
      docker: {}
    workspace:
      name: current
    capset_ids:
      - workbench/repo_tools
    system_prompt: |
      You are Blast Radius Agent, an engineering impact analyst.
```

The local `file` workspace is `.` relative to this compose file. For normal
use, copy this compose file into the root of the repository you want to inspect
so the agent sees that project as its workspace.

`workbench/repo_tools` is a project-scoped OctoBus declaration. `workbench`
selects `octobus_servers.workbench`, while OctoBus receives `repo_tools` as the
capset ID.

## Validate and apply

From this directory:

```bash
agent-compose config
agent-compose up
agent-compose ls
```

From the repository root without installing the binary:

```bash
go run ./cmd/agent-compose --file examples/agent-compose/blast-radius-agent/agent-compose.yml config
go run ./cmd/agent-compose --file examples/agent-compose/blast-radius-agent/agent-compose.yml up
go run ./cmd/agent-compose --file examples/agent-compose/blast-radius-agent/agent-compose.yml ls
```

Expected result:

- `config` prints the normalized `workspaces`, `octobus_servers`, and
  `capset_ids` entries.
- `up` creates or updates the project and the `blast-radius` agent.
- `ls` shows the agent using Docker and `agent-compose-guest:latest`, with its
  scheduler set to `false`.

## Optional OctoBus setup

Replace the placeholder server with your OctoBus endpoint and keep tokens in a
dotenv file or environment variable:

```yaml
env_file:
  - .env

octobus_servers:
  workbench:
    url: ${OCTOBUS_URL}
    token: ${OCTOBUS_TOKEN}
```

The URL must be an absolute `http` or `https` origin, for example
`https://octobus.example`, with no path, query, fragment, or userinfo.

## Example prompts

Use it before implementation:

```bash
agent-compose run blast-radius --prompt "We plan to add project-scoped OctoBus servers to agent-compose.yml. What could this affect?"
```

Use it before review:

```bash
git diff --stat
git diff
agent-compose run blast-radius --prompt "Review the current diff as a blast-radius analysis. Focus on tests, docs, config compatibility, and deployment risk."
```

Clean up the project and any running project sandboxes:

```bash
agent-compose down
```
