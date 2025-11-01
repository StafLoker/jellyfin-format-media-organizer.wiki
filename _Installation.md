## Installation

### Prerequisites

- Python 3.6+
- `transliterate` package
- `requests` package (for TMDB integration)
- TMDB API key (optional, but recommended)

### Recommended: Install with pipx

The easiest way to install and use JFMO is with [pipx](https://pypa.github.io/pipx/), which installs Python applications in isolated environments:

```bash
# Install pipx if you don't have it already
python3 -m pip install --user pipx
python3 -m pipx ensurepath

# Install JFMO
pipx install git+https://github.com/StafLoker/jellyfin-format-media-organizer.git

# Now you can run JFMO from anywhere
jfmo --help
```

To update JFMO when new versions are available:

```bash
pipx upgrade jfmo
```

### Alternative: Setting up a Virtual Environment

If you prefer a virtual environment or are developing JFMO:

```bash
# Clone the repository
git clone https://github.com/StafLoker/jellyfin-format-media-organizer.git
cd jellyfin-format-media-organizer

# Create a virtual environment
python3 -m venv .venv

# Activate the virtual environment
# On Linux/macOS:
source .venv/bin/activate
# On Windows:
.venv\Scripts\activate

# Install dependencies
pip3 install transliterate requests

# Install JFMO in development mode
pip3 install -e .
```

To deactivate the virtual environment when you're done:
```bash
deactivate
```

### Alternative: Installing Globally

If you prefer to install JFMO globally:

```bash
git clone https://github.com/StafLoker/jellyfin-format-media-organizer.git
cd jellyfin-format-media-organizer
pip3 install .
```