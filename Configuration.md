# Configuration

Endpoints can be created in two ways: **pre-provisioned** via plugin configuration, or **manually** through the NetBox UI.

## Pre-provisioned Endpoints

Define endpoints in your `PLUGINS_CONFIG` to have them automatically created when NetBox starts. This is ideal for standardized deployments where every instance should have the same set of widgets.

```python
PLUGINS_CONFIG = {
    'netbox_custom_widget': {
        'verify_ssl': False,  # Global default for all endpoints
        'endpoints': [
            {
                'name': 'My API Status',
                'url': 'https://api.example.com/status',
                'headers': {'Authorization': 'Bearer token123'},
                'mappings': [
                    {'field': 'status', 'label': 'Status', 'color': 'adaptive'},
                    {'field': 'uptime', 'label': 'Uptime', 'suffix': 'hours'},
                ],
                'display_mode': 'list',
                'refresh_interval': 30,
                'link': 'https://api.example.com/dashboard',
            },
        ],
    }
}
```

### How Auto-Provisioning Works

- Endpoints are created via a `post_migrate` signal, which fires when `manage.py migrate` runs
- Uses `update_or_create()` with `name` as the lookup key
- If an endpoint with the same name already exists, its fields are **updated** to match the config
- New endpoints are **created** automatically
- Endpoints removed from config are **not deleted** — remove them manually via the UI if needed

### When Do Endpoints Get Provisioned?

The `post_migrate` signal runs when:
- NetBox starts for the first time with the plugin installed
- You run `manage.py migrate` explicitly
- A new plugin version includes database migrations

**Note:** A simple `docker-compose restart` does **not** trigger `post_migrate`. If you've changed endpoint configs and need to re-provision without a migration, run:

```bash
docker-compose exec -T netbox python manage.py migrate netbox_custom_widget
```

## UI-Created Endpoints

You can also create endpoints directly through the NetBox UI:

1. Navigate to **Plugins > Custom Widget > API Endpoints**
2. Click **+ Add**
3. Fill in the endpoint details (URL, headers, mappings, etc.)
4. Save

UI-created endpoints work identically to pre-provisioned ones. They can be selected when adding dashboard widgets.

### When to Use Each Approach

| Approach | Best For |
|----------|----------|
| **Pre-provisioned** | Standardized deployments, version-controlled configs, endpoints shared across instances |
| **UI-created** | Ad-hoc endpoints, testing, one-off integrations, user-specific widgets |

You can mix both approaches — pre-provisioned endpoints and UI-created endpoints coexist in the same list.

## Global Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `verify_ssl` | `true` | Global default for SSL verification. Individual endpoints can override this. |
| `endpoints` | `[]` | Array of endpoint configurations for auto-provisioning |

## Endpoint Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | string | | **Required.** Display name (also used as widget title and provisioning lookup key) |
| `url` | string | | **Required.** API endpoint URL (max 2000 chars) |
| `http_method` | string | `GET` | `GET` or `POST` |
| `headers` | dict | `{}` | Custom HTTP headers (e.g., `{"Authorization": "Bearer token"}`) |
| `body` | string | `""` | Request body (POST only) |
| `mappings` | array | `[]` | Field mapping configuration — see [Mappings](Mappings) |
| `display_mode` | string | `list` | `list`, `block`, `grid`, or `table` — see [Display Modes](Display-Modes) |
| `refresh_interval` | int | `30` | Auto-refresh seconds (0 to disable) |
| `verify_ssl` | bool | `true` | Verify SSL certificates for this endpoint |
| `timeout` | int | `30` | Request timeout seconds |
| `link` | string | `""` | Custom URL for the link button on the widget |
| `description` | string | `""` | Optional notes |
