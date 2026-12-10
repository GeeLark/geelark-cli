# proxy list

List all proxies with pagination. Optional filters can be combined; only proxies matching all provided filters are returned.

## Key Flags

| Flag | Description |
|------|-------------|
| `--page <n>` | Page number, min 1 (default 1) |
| `--page-size <n>` | Page size, 1-100 (default 10) |
| `--ids <csv>` | Filter by proxy IDs, comma-separated |
| `--serial-nos <csv>` | Filter by proxy serial numbers, comma-separated (max 10, numeric only) |
| `--scheme <text>` | Filter by proxy type: socks5, http, https |
| `--proxy-group-id <csv>` | Filter by proxy group IDs, comma-separated, numeric (`"0"` = ungrouped) |
| `--remark <text>` | Filter by remark, fuzzy match |
| `--config <text>` | Filter by proxy configuration, fuzzy match (format: scheme://server:port) |

## Examples

```bash
# List proxies
geelark-cli proxy list --page 1 --page-size 10

# Filter by ID
geelark-cli proxy list --ids "493188072704313353"

# Filter by proxy group (comma-separated for multiple groups)
geelark-cli proxy list --page 1 --page-size 10 --proxy-group-id "123456789012345678"
geelark-cli proxy list --page 1 --page-size 10 --proxy-group-id "0,123456789012345678"

# Show only ungrouped proxies
geelark-cli proxy list --page 1 --page-size 10 --proxy-group-id "0"

# Combined filters: serial numbers, type, remark, config
geelark-cli proxy list --page 1 --page-size 10 --serial-nos "1,2" --scheme socks5 --remark "test proxy" --config "192.3.8.1"
```

## Response Fields

> Below is the `data` inner structure. The full response is wrapped in the standard envelope (`traceId` / `code` / `msg` / `data`), see [geelark-shared](../../geelark-shared/SKILL.md#api-response-format).

| Field | Type | Description |
|-------|------|-------------|
| `total` | integer | Total count |
| `page` | integer | Current page number |
| `pageSize` | integer | Page size |
| `list[]` | array | Proxy list |
| `list[].id` | string | Proxy ID |
| `list[].serialNo` | integer | Proxy serial number |
| `list[].scheme` | string | Proxy type: socks5, http, https |
| `list[].server` | string | Proxy address |
| `list[].port` | integer | Proxy port |
| `list[].username` | string | Proxy username |
| `list[].password` | string | Proxy password |
| `list[].proxyGroup.id` | string | Proxy group ID (`"0"` = ungrouped) |
| `list[].proxyGroup.name` | string | Proxy group name |
