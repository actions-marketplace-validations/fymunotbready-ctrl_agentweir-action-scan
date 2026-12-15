# agentweir scan

Read-only scan of AI agent and MCP config files for risky settings.

```yaml
- uses: fymunotbready-ctrl/agentweir/actions/agent-scan@v0.4.0
  with:
    path: .
```

## Inputs

| Input | Required | Default | What it does |
|---|---|---|---|
| `path` | no | `.` | File or folder to scan. |
| `fail-on-high` | no | `true` | Fail the job when a high-severity finding is present. |

The scan is pattern-based and read-only. No findings is not proof of safety.

Project: https://github.com/fymunotbready-ctrl/agentweir. Licence: FSL-1.1-MIT.
