# NetBox Custom Widget

A NetBox plugin for configurable dashboard widgets that call external APIs and display results. Inspired by [Homepage's](https://gethomepage.dev/) Custom API widget.

## Quick Links

- [Installation](Installation)
- [Configuration](Configuration)
- [Display Modes](Display-Modes)
- [Color Options](Color-Options)
- [Mappings](Mappings)
- [Examples](Examples)
- [Changelog](https://github.com/sieteunoseis/netbox-custom-widget/blob/main/CHANGELOG.md)

## Features

- Call any HTTP API endpoint (GET/POST) and display JSON results on your NetBox dashboard
- Configurable field mappings with dot-notation for nested JSON access
- Auto-refresh via HTMX at configurable intervals
- Multiple display modes: **list**, **block**, **grid**, **table**
- Three color systems: **adaptive** (keyword-based), **static** (fixed), **threshold** (numeric ranges)
- Pre-define endpoints in plugin configuration for automatic provisioning
- Full CRUD interface for managing API endpoints through the UI
- Custom link button on each widget

## Requirements

| Component | Version |
|-----------|---------|
| NetBox | 4.0+ |
| Python | 3.10+ |

## Quick Start

1. Install the plugin:
   ```bash
   pip install netbox-custom-widget
   ```

2. Add to NetBox configuration:
   ```python
   PLUGINS = ['netbox_custom_widget']
   ```

3. (Optional) Pre-define endpoints in `PLUGINS_CONFIG` — see [Configuration](Configuration)

4. Add widgets to your dashboard: **+** > **Custom API** > select endpoint

## Support

- **Issues**: [GitHub Issues](https://github.com/sieteunoseis/netbox-custom-widget/issues)

## License

This plugin is licensed under the [Apache License 2.0](https://github.com/sieteunoseis/netbox-custom-widget/blob/main/LICENSE).
