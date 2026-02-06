# Arc Bookmark Extractor

A Python utility to export your Arc Browser bookmarks to standard HTML format. This is particularly useful for migrating bookmarks to other browsers like Chrome, Safar, or Firefox, especially when you want to keep your Arc Spaces organized.

## Features

- **Global Export**: Export all your bookmarks into a single HTML file.
- **Per-Space Export**: Export each Arc Space as a separate HTML file. This is ideal for importing bookmarks into different Chrome profiles.
- **Pinned & Unpinned Support**: Optionally include unpinned tabs in your export.
- **Colorful Terminal Output**: Clear, color-coded logging to track the extraction process.

## Prerequisites

- **macOS**: This tool is currently **only tested and verified on macOS**.
- **Python 3.6+**: Ensure you have Python 3 installed.

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/M0hammedHaris/arc_bookmark_extractor.git
   cd arc_bookmark_extractor
   ```

2. (Optional) Create a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

## Usage

The main script is `book_mark_extractor.py`.

### Basic Export
To export all bookmarks to a default filename (`arc_bookmarks_YYYY_MM_DD.html`):
```bash
python3 book_mark_extractor.py
```

### Export Per Space
To export each space as a separate HTML file (useful for multi-profile setups):
```bash
python3 book_mark_extractor.py --per-space
```

### Include Unpinned Tabs
By default, only pinned bookmarks are exported. To include all tabs:
```bash
python3 book_mark_extractor.py --all
```

### Full Options
```bash
usage: book_mark_extractor.py [-h] [-s] [-o OUTPUT] [-v] [--include-unpinned] [--all] [--per-space] [--output-dir OUTPUT_DIR] [--version]

Export Arc Browser bookmarks to HTML format.

options:
  -h, --help            show this help message and exit
  -s, --silent          silence all output
  -o OUTPUT, --output OUTPUT
                        specify the output file path
  -v, --verbose         enable verbose output
  --include-unpinned    include unpinned spaces in export (default: only pinned)
  --all                 export from all containers and include unpinned spaces
  --per-space           export each space as a separate HTML file (for importing into different Chrome profiles)
  --output-dir OUTPUT_DIR
                        specify the output directory for per-space export (used with --per-space)
  --version             print Git version information and exit
```

## How it works

Arc Browser stores its sidebar data in a JSON file called `StorableSidebar.json` located in `~/Library/Application Support/Arc/`. This script reads that JSON, parses the structure of your spaces and folders, and converts them into the standard Netscape Bookmark HTML format.

## Tested On
- macOS (Latest versions)

## License
MIT
