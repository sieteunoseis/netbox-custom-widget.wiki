# Mappings

Mappings define how JSON response data is extracted and displayed. Each endpoint has a `mappings` array containing one or more mapping objects.

## Mapping Fields

| Key | Type | Required | Description |
|-----|------|----------|-------------|
| `field` | string | Yes | Dot-notation path to JSON value |
| `label` | string | No | Display label shown in the widget |
| `additional_field` | string | No | Second field shown on same row (replaces value in list mode) |
| `color` | string | No | `"adaptive"`, `"threshold"`, or a static color name — see [Color Options](Color-Options) |
| `thresholds` | array | No | Threshold rules (required when `color` is `"threshold"`) |
| `format` | string | No | `"text"` (default) or `"number"` (adds comma separators) |
| `suffix` | string | No | Text appended after the value (e.g., `"hours"`, `"ms"`) |

## Field Path Syntax

The `field` property uses dot-notation to traverse the JSON response:

| Path | JSON Structure | Result |
|------|----------------|--------|
| `status` | `{"status": "OK"}` | `OK` |
| `data.count` | `{"data": {"count": 42}}` | `42` |
| `0.name` | `[{"name": "web"}]` | `web` |
| `servers.0.ip` | `{"servers": [{"ip": "10.0.0.1"}]}` | `10.0.0.1` |

- Use numeric keys for array indices: `0`, `1`, `2`, etc.
- Paths can be nested to any depth: `a.b.c.d`

## Additional Field

The `additional_field` property extracts a second value from the JSON. How it's displayed depends on the display mode:

- **List mode**: The additional field value replaces the main value on the right side. The main `field` value becomes the left label.
- **Block/Grid mode**: The additional field value is shown below the main value.
- **Table mode**: The additional field value is shown on a second line within the cell.

### Example

```python
{'field': '0.name', 'additional_field': '0.status', 'color': 'adaptive'}
```

Given JSON `[{"name": "ccagent.exe", "status": "Active"}]`:
- In list mode: `ccagent.exe` on the left, colored `Active` badge on the right

## Format Options

| Format | Description | Example |
|--------|-------------|---------|
| `text` | Default, displays as-is | `12345` |
| `number` | Adds comma separators | `12,345` |

## Suffix

Append units or other text after the value:

```python
{'field': 'uptime', 'label': 'Uptime', 'suffix': 'hours'}
```

Renders as: `Uptime: 482 hours`
