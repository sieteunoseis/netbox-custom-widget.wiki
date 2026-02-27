Common use cases and configuration recipes.

## Single Number Widget (Block Mode)

Display a single metric as a large centered badge — ideal for ticket counts, sensor totals, or any numeric KPI.

```python
{
    'name': 'JIRA Open Tickets',
    'url': 'https://api.example.com/tickets/count',
    'headers': {'Authorization': 'Bearer token123'},
    'mappings': [
        {
            'field': 'total',
            'label': 'Open Tickets',
            'color': 'threshold',
            'thresholds': [
                {'lt': 5, 'color': 'green'},
                {'lt': 15, 'color': 'orange'},
                {'color': 'red'},
            ],
        },
    ],
    'display_mode': 'block',
    'refresh_interval': 30,
    'link': 'https://jira.example.com/dashboard',
}
```

**How it works:**
- The value renders as a large centered badge
- Threshold coloring changes the badge color based on the count
- The `label` ("Open Tickets") appears below the badge
- The widget title comes from the endpoint `name`
- The `link` adds a button to open the external dashboard

**Tip:** For a single number widget, use one mapping with a color class. Block mode renders colored items as large centered badges. To show just the number without a label, omit the `label` field.

## Multi-Metric Summary (Grid Mode)

Display multiple counts side-by-side with PRTG-style badges.

```python
{
    'name': 'Ticket Summary',
    'url': 'https://api.example.com/tickets/summary',
    'mappings': [
        {'field': 'total', 'label': 'Total', 'color': 'threshold',
         'thresholds': [{'lt': 5, 'color': 'green'}, {'lt': 15, 'color': 'orange'}, {'color': 'red'}]},
        {'field': 'unresolved', 'label': 'Unresolved', 'color': 'danger'},
        {'field': 'in_progress', 'label': 'In Progress', 'color': 'primary'},
        {'field': 'waiting', 'label': 'Waiting', 'color': 'warning'},
    ],
    'display_mode': 'grid',
    'refresh_interval': 60,
    'link': 'https://jira.example.com/dashboard',
}
```

**How it works:**
- Each mapping becomes a column with a large badge and label underneath
- Columns are automatically distributed across the widget width
- Mix threshold and static colors as needed

## Process Status Monitoring (List Mode)

Monitor services with adaptive color coding — great for UCCE, server processes, or any service with status values.

```python
{
    'name': 'Server Processes',
    'url': 'https://api.example.com/processes',
    'mappings': [
        {'field': '0.name', 'additional_field': '0.status', 'color': 'adaptive'},
        {'field': '1.name', 'additional_field': '1.status', 'color': 'adaptive'},
        {'field': '2.name', 'additional_field': '2.status', 'color': 'adaptive'},
    ],
    'display_mode': 'list',
    'refresh_interval': 5,
}
```

**How it works:**
- Each mapping shows a process name on the left and its status badge on the right
- Adaptive coloring automatically maps status text to colors:
  - "Active" → blue, "Running" → green, "Down" → red, "Standby" → orange
- Short refresh interval (5s) for near-real-time monitoring

**Tip:** Place two list widgets side-by-side for Side A / Side B monitoring:

```
┌──────────────────┐ ┌──────────────────┐
│ Server A         │ │ Server B         │
│ ccagent  ACTIVE  │ │ ccagent  ACTIVE  │
│ mdsproc  ACTIVE  │ │ mdsproc  STANDBY │
│ ↻ 5s             │ │ ↻ 5s             │
└──────────────────┘ └──────────────────┘
```

## On-Call Engineer (Block Mode)

Display on-call status with key-value pairs.

```python
{
    'name': 'TUCE On-Call',
    'url': 'https://api.example.com/oncall',
    'headers': {'Authorization': 'Bearer token123'},
    'mappings': [
        {'field': 'OnCallAssignedName', 'label': 'Name'},
        {'field': 'OnCallAssignedStatus', 'label': 'Status'},
        {'field': 'OnCallAssignedMessagingId', 'label': 'ID'},
    ],
    'display_mode': 'block',
    'refresh_interval': 30,
}
```

**How it works:**
- Items without a color class render as standard label/value pairs (label in muted text, value in bold)
- Items with a color class render as large centered badges
- Block mode handles both styles in the same widget

## Public API Examples (No Auth Required)

These examples use free public APIs and work out of the box — great for testing the plugin.

### NVD CVE Database (Block Mode)

Display the total number of CVEs in the NIST National Vulnerability Database.

```python
{
    'name': 'NVD CVE Database',
    'url': 'https://services.nvd.nist.gov/rest/json/cves/2.0?resultsPerPage=0',
    'mappings': [
        {'field': 'totalResults', 'label': 'Total CVEs', 'format': 'number', 'color': 'danger'},
    ],
    'display_mode': 'block',
    'refresh_interval': 3600,
    'link': 'https://nvd.nist.gov/',
}
```

Returns `{"totalResults": 335075, ...}` — rendered as a large red badge with comma formatting.

### GitHub Repository Stats (Grid Mode)

Display stars, issues, and forks for any public GitHub repository.

```python
{
    'name': 'NetBox GitHub',
    'url': 'https://api.github.com/repos/netbox-community/netbox',
    'mappings': [
        {'field': 'stargazers_count', 'label': 'Stars', 'format': 'number', 'color': 'warning'},
        {'field': 'open_issues_count', 'label': 'Issues', 'format': 'number', 'color': 'danger'},
        {'field': 'forks_count', 'label': 'Forks', 'format': 'number', 'color': 'primary'},
    ],
    'display_mode': 'grid',
    'refresh_interval': 300,
    'link': 'https://github.com/netbox-community/netbox',
}
```

Works with any public repo — just change the URL path.

## Windmill Integration

If you use [Windmill](https://www.windmill.dev/) for workflow automation, you can call Windmill job endpoints directly.

### GET with Base64 Payload

```python
{
    'name': 'Ticket Counts',
    'url': 'https://windmill.example.com/api/w/devops/jobs/run_wait_result/p/f/scripts/get_counts?payload=eyJxdWVyeSI6ICJ0ZXN0In0=',
    'headers': {'Authorization': 'Bearer your-windmill-token'},
    'mappings': [
        {'field': 'total', 'label': 'Total', 'color': 'threshold',
         'thresholds': [{'lt': 10, 'color': 'green'}, {'color': 'red'}]},
    ],
    'display_mode': 'block',
    'refresh_interval': 60,
}
```

### POST with JSON Body

```python
{
    'name': 'Ticket Counts',
    'url': 'https://windmill.example.com/api/w/devops/jobs/run_wait_result/p/f/scripts/get_counts',
    'http_method': 'POST',
    'headers': {
        'Authorization': 'Bearer your-windmill-token',
        'Content-Type': 'application/json',
    },
    'body': '{"query": "test"}',
    'mappings': [
        {'field': 'total', 'label': 'Total', 'color': 'threshold',
         'thresholds': [{'lt': 10, 'color': 'green'}, {'color': 'red'}]},
    ],
    'display_mode': 'block',
    'refresh_interval': 60,
}
```
