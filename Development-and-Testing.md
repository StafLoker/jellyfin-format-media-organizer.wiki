## Development and Testing

JFMO includes a development script to set up a test environment for easy testing and development.


### Project Structure

```
jfmo/
├── __init__.py                # Package initialization and version
├── __main__.py                # Main entry point
├── cli.py                     # Command-line interface
├── config.py                  # Configuration handler
├── detectors/                 # Media detection modules
│   ├── __init__.py
│   ├── quality.py             # Quality detection
│   ├── season_episode.py      # TV show season/episode detection
│   └── year.py                # Year detection
├── metadata/                  # Metadata providers
│   ├── __init__.py
│   └── tmdb.py                # TMDB integration
├── processors/                # Media processors
│   ├── __init__.py
│   ├── media_processor.py     # Base processor class
│   ├── movie_processor.py     # Movie processing
│   ├── series_processor.py    # TV series processing
│   └── directory_processor.py # Directory processing
└── utils/                     # Utility modules
    ├── __init__.py
    ├── colors.py              # Terminal colors
    ├── config_file.py         # Config file handling
    ├── file_ops.py            # File operations
    ├── interactive_ui.py      # Interactive UI
    ├── logger.py              # Logging
    ├── output_formatter.py    # Output formatting
    └── transliteration.py     # Transliteration support
```

### Setting up a Test Environment

```bash
# Make the script executable
chmod +x dev/setup_test_env.sh

# Run the script to create a test environment
./dev/setup_test_env.sh
```

This will create a `test_environment` directory with:
- Sample movie files
- Sample TV show files and directories
- Test configuration with your current user permissions
- Directory structure for testing

### Using the Test Environment

The test script will output commands to run JFMO with the test environment:

```bash
# Run in test mode (no actual changes)
python3 -m jfmo --config ./test_environment/config/jfmo_test_config.json --test

# Run with actual changes
python3 -m jfmo --config ./test_environment/config/jfmo_test_config.json
```

Since the test environment uses your current user, you don't need to use `sudo` for testing.

## Extending JFMO

JFMO is built with a modular architecture that makes it easy to extend:

```
jfmo/
├── detectors/       # Add new content detection algorithms
├── processors/      # Add new media processing methods
├── metadata/        # Add new metadata sources
└── utils/           # Add new utility functions
```