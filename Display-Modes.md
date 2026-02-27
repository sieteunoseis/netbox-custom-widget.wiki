# Display Modes

Each endpoint has a `display_mode` that controls how data is rendered in the widget.

## List

Best for key-value pairs and process status monitoring.

```
┌─────────────────────────────┐
│ Server Processes            │
├─────────────────────────────┤
│ ccagent.exe        [ACTIVE] │
│ mdsproc.exe        [ACTIVE] │
├─────────────────────────────┤
│ ↻ 5s                    ⚙   │
└─────────────────────────────┘
```

- Label on the left, value/badge on the right
- `additional_field` replaces value on the right when both are present
- Items separated by borders

## Block

Best for single metrics with large badges.

```
┌─────────────────────────────┐
│ JIRA Open Tickets           │
├─────────────────────────────┤
│                             │
│          [ 12 ]             │
│       Open Tickets          │
│                             │
├─────────────────────────────┤
│ ↻ 30s                 ↗ ⚙   │
└─────────────────────────────┘
```

- Items with a color class render as large centered badges with label below
- Items without color render as standard label/value pairs
- Ideal for single-number KPIs (ticket counts, sensor totals)

## Grid

Best for multi-metric summaries (PRTG-style).

```
┌──────────────────────────────────────────┐
│ Ticket Summary                           │
├──────────────────────────────────────────┤
│  [58]       [1]       [0]       [1]      │
│  Total   Unresolved  In Prog  Waiting    │
├──────────────────────────────────────────┤
│ ↻ 60s                             ↗  ⚙   │
└──────────────────────────────────────────┘
```

- Badges displayed side-by-side in equal columns
- Large badge with label underneath
- Automatically distributes across available width

## Table

Best for tabular data with headers.

```
┌──────────────────────────────────────────┐
│ Status                    Count          │
├──────────────────────────────────────────┤
│ Active                    42             │
└──────────────────────────────────────────┘
```

- Standard HTML table with headers from labels
- Supports color classes and additional fields
