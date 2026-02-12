# openaudible-fix

A macOS CLI tool for diagnosing and fixing [OpenAudible](https://github.com/openaudible/openaudible) library issues — particularly books that appear greyed out despite existing on disk. Also generates an OpenAudible-compatible `books.json` from audiobook file metadata.

## The Problem

OpenAudible may show `.m4b` files as greyed out (indicating "needs download") even though the files exist in the library folder. Common causes:

1. **Files in the wrong directory.** OpenAudible expects converted files in `~/Library/OpenAudible/books/books/`, but they may have been placed in `~/Library/OpenAudible/books/` (one level up). This is the most common cause.
2. **Stale `files` array in `books.json`.** The `files` array in `books.json` may only reference cover art, not audio files.

## Requirements

- Python 3.8+
- `ffprobe` (from [FFmpeg](https://ffmpeg.org/)) on PATH (only needed for `--generate` mode)

```bash
brew install ffmpeg
```

## Usage

### Diagnose greyed-out books

Start here. This checks the OpenAudible status, file locations, and reports the root cause:

```bash
./openaudible-fix --diagnose
```

Example output:
```
OpenAudible status:
  Version:     4.7.1
  Books:       223
  To_Download: 212

File locations:
  ~/Library/OpenAudible/books/
    m4b: 214    mp3: 74
  ~/Library/OpenAudible/books/books/
    m4b: 6    mp3: 4

DIAGNOSIS: Files are in the wrong directory.
  OpenAudible looks for converted files in: .../books/books/
  But 212 m4b and 73 mp3 files are in: .../books/

  This is why books appear greyed out. To fix:
    ./openaudible-fix --relocate --dry-run   # preview
    ./openaudible-fix --relocate             # move files
```

### Relocate misplaced files

Preview what would be moved:

```bash
./openaudible-fix --relocate --dry-run
```

Move the files (quit OpenAudible first):

```bash
./openaudible-fix --relocate
```

### Audit an existing books.json

Check for mismatches between `books.json` entries and files on disk:

```bash
./openaudible-fix -a ~/Library/OpenAudible/books/books.json
```

Reports orphaned entries, untracked files, missing metadata fields, and `files` array mismatches.

### Fix files array in books.json

Patch the `files` array in-place to match what's actually on disk (backs up original automatically):

```bash
./openaudible-fix -f ~/Library/OpenAudible/books/books.json
```

Or write to a separate file first to preview:

```bash
./openaudible-fix -f ~/Library/OpenAudible/books/books.json -o /tmp/books_fixed.json
```

### Generate a new books.json from scratch

Scans audio files and extracts embedded metadata via `ffprobe`:

```bash
# Pretty-print to file
./openaudible-fix -p -o books.json

# Compact JSON to stdout
./openaudible-fix

# From a custom directory
./openaudible-fix -d /path/to/books -p -o output.json

# Quiet mode (no progress on stderr)
./openaudible-fix -q -o books.json
```

### Options

| Flag | Description |
|---|---|
| `--diagnose` | Diagnose why books appear greyed out in OpenAudible |
| `--relocate` | Move misplaced audio files to where OpenAudible expects them |
| `--dry-run` | Preview relocate without moving files |
| `-a, --audit JSON_FILE` | Audit an existing books.json against files on disk |
| `-f, --fix JSON_FILE` | Fix `files` array to match disk (backs up original to `.bak`) |
| `-d, --dir PATH` | Books directory (default: `~/Library/OpenAudible/books`) |
| `-o, --output PATH` | Output file (default: stdout, or in-place for `--fix`) |
| `-p, --pretty` | Pretty-print JSON |
| `-q, --quiet` | Suppress progress output |

### Metadata Sources (for generate mode)

| Source | Coverage | Fields |
|---|---|---|
| **MP3 `json64` tag** | Books with MP3 | Full record — title, author, narrator, chapters, ASIN, genre, ratings, purchase date, etc. OpenAudible embeds the complete book record as base64-encoded JSON. |
| **M4B tags + chapters** | M4B-only books | Basic fields — title, author, narrator, chapters, duration, copyright, description. Audible API-only fields (ASIN, genre, ratings) are unavailable. |

## Limitations

- Books with no audio file (e.g. cover-image-only entries) are skipped during generation.
- M4B-only books lack Audible API metadata (ASIN, genre, ratings, purchase date, series info).
- `download_link` and `user_id` are session-private and not embedded in audio files.
- Ratings in MP3 `json64` reflect the snapshot at time of MP3 creation, not current values.
