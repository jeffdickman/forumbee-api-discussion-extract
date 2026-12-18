# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A collection of Python scripts for extracting discussion data from the Forumbee API (v2). Scripts fetch categories and posts, outputting results to the console or CSV files in `./outputs/`.

## Configuration

All scripts require a `config.py` file (gitignored) with:

```python
API_TOKEN = "your-api-token"
DOMAIN = "your-forumbee-domain.com"  # without protocol or trailing slash
```

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Running the Scripts

```bash
# Test API connectivity
python test-connection.py
python test-connection.py --token "your-token" --domain "example.com"

# List all categories
python get-categories.py

# List all categories and their posts (console output)
python get-categories-post-list.py

# Extract post text to CSV files in ./outputs/
python get-post-text.py
```

## Architecture

Each script is standalone and imports `API_TOKEN` and `DOMAIN` from `config.py`. There is no shared module — `get_all_categories()` is duplicated across scripts.

- **`test-connection.py`** — validates domain format and tests auth with a single API call
- **`get-categories.py`** — lists categories only
- **`get-categories-post-list.py`** — fetches categories then posts per category (up to 1000, no pagination)
- **`get-post-text.py`** — fetches categories then paginates through all posts, saving per-category CSV files to `./outputs/` with timestamps in filenames

The API uses CSV output format (`output=csv`) parsed via `csv.DictReader`. Nested fields (e.g., `author.name`) come back as flat CSV column names.
