# Installation

## Install from PyPI

```bash
pip install netbox-custom-widget
```

## Add to NetBox Configuration

Add the plugin to your NetBox `configuration.py` or `plugins.py`:

```python
PLUGINS = [
    'netbox_custom_widget',
]
```

## Restart NetBox

```bash
# Docker
docker-compose restart netbox

# Systemd
sudo systemctl restart netbox
```

The plugin will automatically run database migrations on startup.

## Verify Installation

After restarting, navigate to **Plugins > Custom Widget > API Endpoints** to confirm the plugin is loaded.
