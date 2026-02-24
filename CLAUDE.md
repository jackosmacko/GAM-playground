# CLAUDE.md

This file provides context and guidance for AI assistants working in this repository.

## Repository Overview

**GAM-playground** is a collection of Bash utility scripts for Google Workspace (formerly G Suite) administration using [GAM (Google Workspace Administration Manager)](https://github.com/jay0lee/GAM). Scripts automate bulk permission and sharing management tasks that would otherwise require manual work in the Google Admin console.

## Project Structure

```
GAM-playground/
├── README.md                  # Brief project description and setup pointer
├── CLAUDE.md                  # This file
└── domain-read-removal.sh     # Removes domain-level read sharing from a user's Drive files
```

## Technology Stack

- **Language:** Bash shell scripting
- **External dependency:** GAM (Google Workspace Administration Manager)
  - Must be pre-installed and configured before running any script
  - Official repo: https://github.com/jay0lee/GAM
  - Default expected path: `~/bin/gam/gam` (configurable per script)
- **System tools used:** `grep`, `cut`, `tr`, standard POSIX utilities

## Prerequisites

There is no build system, package manager, or dependency installer. Before running any script:

1. Install and configure GAM for your Google Workspace domain (see https://github.com/jay0lee/GAM)
2. Ensure your GAM service account or admin credentials have the necessary Drive API scopes
3. Verify or update the `gam=~/bin/gam/gam` path at the top of each script if GAM is installed elsewhere

## Running Scripts

Scripts are invoked directly from the shell. Each script documents its expected arguments in its header comments.

```bash
# Make executable if needed
chmod +x domain-read-removal.sh

# Run with required argument
./domain-read-removal.sh user@example.com
```

## Script Reference

### `domain-read-removal.sh`

**Purpose:** Removes domain-level read permissions (i.e., "Share with anyone from example.com") from all Drive files and folders owned by a specified user.

**Usage:**
```bash
./domain-read-removal.sh <user-email>
# Example: ./domain-read-removal.sh johnny.cage@example.com
```

**What it does:**
1. Takes a Google Workspace user email as its sole argument
2. Queries GAM for all Drive files shared (`shared=True`) and owned by that user
3. Writes the list of file IDs to a temp file `sharelist_<email>.txt`
4. Iterates over each file ID:
   - Checks for a `type: domain` permission entry
   - If found, deletes that permission via GAM
   - If not found, logs "No changes made to: <file-id>"
5. Sleeps 0.1 seconds between files to avoid Google Workspace API quota limits

**Side effects:**
- Creates a file named `sharelist_<email>.txt` in the current working directory (not cleaned up automatically)
- Permanently removes sharing permissions — test with a non-production user first

**Known issues in current code:**
- Line 13 uses `//` comment syntax (JavaScript-style) instead of `#` — this is a syntax error in strict shells but bash silently treats it as a failed command in some contexts; it does not affect execution of the surrounding lines
- Variables `$1` and `$permid` are unquoted in `[ -z $1 ]` and `[ -z $permid ]` checks — this works in practice but will fail if the value contains spaces; the correct form is `[ -z "$1" ]`
- The temp file `sharelist_<email>.txt` is not removed after the script finishes

## Conventions for Adding New Scripts

When adding new GAM utility scripts to this repository, follow these conventions:

1. **Header comment block** — Start each script with comments describing:
   - What the script does
   - Required arguments and their format
   - Any side effects (files created, permissions modified)

2. **Argument validation** — Check for missing or empty required arguments at the top and `exit 1` with a descriptive message

3. **GAM path variable** — Declare `gam=~/bin/gam/gam` near the top as a named variable so users can easily update the path

4. **API throttling** — Include `sleep 0.1` (or appropriate delay) inside loops that make repeated GAM calls to avoid hitting Google Workspace API quota limits

5. **Naming** — Use lowercase hyphen-separated names that describe the operation (e.g., `domain-read-removal.sh`, `transfer-ownership.sh`)

6. **Comment syntax** — Use `#` for all comments (not `//`)

7. **Quote variables** — Always quote variables used in conditionals and string contexts: `"$1"`, `"$permid"`, etc.

## No Build, Test, or Lint System

This repository has no:
- Build pipeline
- Test suite
- Linter or formatter configuration
- CI/CD configuration

Scripts should be manually tested against a non-production Google Workspace user before running on real accounts.

## Repository History

All committed scripts were written in July 2020. The repository is intended as a growing collection of reusable GAM utilities.
