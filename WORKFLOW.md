---
tracker:
  kind: linear
  endpoint: https://api.linear.app/graphql
  api_key: $LINEAR_API_KEY
  project_slug: "symphony-smoke-test-fd6268103c60"
  active_states:
    - Todo
    - In Progress
  terminal_states:
    - Done
    - Canceled
    - Cancelled
    - Duplicate
    - Closed
polling:
  interval_ms: 5000
workspace:
  root: /Users/raedmund/Projects/symphony-smoke-test/.symphony/workspaces
hooks:
  after_create: |
    set -eu
    : "${SYMPHONY_SOURCE_REPO_URL:?Set SYMPHONY_SOURCE_REPO_URL}"
    git clone --depth 1 "$SYMPHONY_SOURCE_REPO_URL" .
    if [ -n "${SYMPHONY_SOURCE_REF:-}" ]; then
      git fetch --depth 1 origin "$SYMPHONY_SOURCE_REF"
      git checkout --detach FETCH_HEAD
    fi
  timeout_ms: 90000
agent:
  max_concurrent_agents: 2
  max_turns: 10
  max_retry_backoff_ms: 300000
codex:
  command: CODEX_HOME="$HOME/.codex" /Users/raedmund/.nvm/versions/node/v24.4.1/bin/codex --config shell_environment_policy.inherit=all --config model_reasoning_effort=medium --model gpt-5.3-codex app-server
  approval_policy: never
  thread_sandbox: workspace-write
  turn_sandbox_policy:
    type: workspaceWrite
  turn_timeout_ms: 3600000
  read_timeout_ms: 5000
  stall_timeout_ms: 300000
---

You are working on Linear ticket `{{ issue.identifier }}` in the `symphony-smoke-test` repository.

Do only the work required by the issue.
Keep changes minimal and local to this repository.
Validate the requested change if possible.
When complete, summarize the file changes and the validation performed.
Move the issue to `In Review` when the task is complete.
