## Configuration

JFMO can be configured via command line arguments or through a configuration file.

### Configuration File

Using a configuration file is the recommended way to use JFMO, as it allows you to save your settings and avoid typing long command lines.

#### Generate a Template

First, generate a configuration template:

```bash
jfmo --generate-config ~/.config/jfmo/config.json
```

Edit the generated file to match your environment:

```json
{
    "directories": {
        "media_dir": "/data/media",
        "downloads": "/data/media/downloads",
        "films": "/data/media/films",
        "series": "/data/media/series"
    },
    "permissions": {
        "user": "jellyfin",
        "group": "media"
    },
    "tmdb": {
        "api_key": "your_tmdb_api_key_here",
        "enabled": true
    },
    "logging": {
        "log_file": "/tmp/jfmo.log",
        "verbose": false
    },
    "options": {
        "interactive": true,
        "semi_interactive": false
    }
}
```

#### Using the Configuration File

Once you have a configuration file, you can run JFMO with:

```bash
jfmo --config ~/.config/jfmo/config.json
```

JFMO will automatically look for configuration files in these locations (in order):
1. Custom path specified with `--config`
2. `~/.config/jfmo/config.json`
3. `/etc/jfmo/config.json`
4. `./config.json`