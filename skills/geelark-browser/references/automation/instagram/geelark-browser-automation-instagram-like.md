# browser automation instagram-like

Create an Instagram automation task to browse and like posts in the feed.

## Key Flags

| Flag | Description |
|------|-------------|
| `--eid <text>` | Environment ID (required) |
| `--schedule-at <n>` | Schedule time, second-level timestamp (required) |
| `--duration <n>` | Duration in minutes, max 60; if not passed or 0, the duration is random |
| `--name <text>` | Task name (max 128 chars) |
| `--remark <text>` | Remark (max 200 chars) |

## Examples

```bash
# Like Instagram feed posts
geelark-cli browser automation instagram-like --eid "557536075321468390" --schedule-at 1741846843

# With duration and name
geelark-cli browser automation instagram-like --eid "557536075321468390" --schedule-at 1741846843 --duration 30 --name "myTask"
```

## Response Fields

> Below is the `data` inner structure. The full response is wrapped in the standard envelope (`traceId` / `code` / `msg` / `data`), see [geelark-shared](../../../../geelark-shared/SKILL.md#api-response-format).

| Field | Type | Description |
|-------|------|-------------|
| `taskId` | string | Created task ID |
