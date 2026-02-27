# Color Options

Each mapping can have a `color` property that controls how values are visually styled. There are three color systems.

## Adaptive (`"color": "adaptive"`)

Automatically colors based on keywords found in the value text. Case-insensitive matching.

| Keywords | Color | Use Case |
|----------|-------|----------|
| active, insvc, in service | Blue | Cisco UCCE process status |
| up, ok, running, online, healthy, on duty | Green | Service health, on-call |
| down, isolated, error, failed, offline, critical | Red | Outages, failures |
| standby, idle, not active, configured, warning, degraded, paused | Orange | Degraded states |

If no keyword matches, no badge color is applied.

### Example

```python
{'field': '0.status', 'label': 'Agent', 'color': 'adaptive'}
```

A value of `"ACTIVE"` renders as a **blue** badge. A value of `"DOWN"` renders **red**.

## Static (`"color": "<name>"`)

Fixed color applied to the field regardless of value. Use when you always want a specific color.

| Color Name | Appearance |
|------------|------------|
| `success` | Green |
| `warning` | Orange |
| `danger` | Red |
| `info` | Cyan |
| `primary` | Blue |
| `secondary` | Muted/Gray |

### Example

```python
{'field': 'in_progress', 'label': 'In Progress', 'color': 'primary'}
```

The value always renders as a **blue** badge.

## Threshold (`"color": "threshold"`)

Numeric range-based coloring. Rules are evaluated top-to-bottom; the first matching rule wins.

### Example

```python
{
    'field': 'ticket_count',
    'label': 'Open Tickets',
    'color': 'threshold',
    'thresholds': [
        {'lt': 5, 'color': 'green'},     # < 5: green
        {'lt': 15, 'color': 'orange'},    # < 15: orange
        {'color': 'red'},                 # default: red
    ],
}
```

### Operators

| Operator | Meaning |
|----------|---------|
| `lt` | Less than |
| `gt` | Greater than |
| *(none)* | Default / catch-all (always matches) |

### Available Threshold Colors

`red`, `orange`, `green`, `blue`, `cyan`, `purple`, `yellow`

### Evaluation Rules

1. Rules are checked in order (top to bottom)
2. The **first** matching rule determines the color
3. A rule without `lt` or `gt` acts as a **default** — put it last
4. If no rule matches, no color is applied
5. Non-numeric values receive no color

### Tips

- Always include a catch-all rule at the end (a rule with just `color` and no operator)
- Use `lt` for escalating thresholds: `< 5 green`, `< 15 orange`, `default red`
- Use `gt` for decreasing thresholds when high values are good
