# winhandles
[![日本語](https://img.shields.io/badge/lang-日本語-red)](README.md)
[![English](https://img.shields.io/badge/lang-English-blue)](README.en.md)
[![Release](https://img.shields.io/github/v/release/aviscaerulea/winhandles)](https://github.com/aviscaerulea/winhandles/releases/latest)
[![License](https://img.shields.io/github/license/aviscaerulea/winhandles)](LICENSE)
[![Build](https://github.com/aviscaerulea/winhandles/actions/workflows/release.yml/badge.svg)](https://github.com/aviscaerulea/winhandles/actions/workflows/release.yml)

A CLI tool that investigates and reports system-wide Windows handle consumption per process.
Use it to identify the process responsible when Task Manager's "Handles" count grows abnormally.

## Features

- Per-process totals: Aggregates system-wide handles per process and shows them sorted by consumption.
- Type breakdown: Shows per-process counts by type, such as File, Process, and Event.
- Process details: When a PID is given, shows that process's handles with their object names.
- System process analysis: When PID 4 is given, groups File handles by path to find the driver behind them.
- Saving output: Results can be redirected to a file or pipe to save them or pass them to other tools.

## Installation

### Requirements

- Windows 10/11 (x64)
- Must be run with administrator privileges. Running without them exits with an error.
  (`--help` can be shown without administrator privileges.)

### Steps

#### From the release ZIP

Download `winhandles-<version>-x64.zip` from the [releases page](https://github.com/aviscaerulea/winhandles/releases/latest).
Place the extracted `winhandles.exe` in any directory and add that directory to PATH.

#### From Scoop

```
scoop bucket add aviscaerulea https://github.com/aviscaerulea/scoop-bucket
scoop install aviscaerulea/winhandles
```

## Usage

```
winhandles [options]

Options:
  --top N    Show the top N processes (default: 20)
  --all      Show all processes
  --pid PID  Show detailed handles for the given PID
             (also shows a driver breakdown when PID is 4)
  --help     Show help
```

### Basic examples

```
# Show the top 20 processes
winhandles

# Show the top 50 processes
winhandles --top 50

# Show all processes
winhandles --all

# Show details for PID 1234
winhandles --pid 1234

# Show a driver breakdown for the System process
winhandles --pid 4

# Save the results for all processes to a file
winhandles --all > handles.txt
```

## Limitations

- The names of some handles, such as named pipes, cannot always be retrieved; such handles are left out of the name list (with `--pid 4`, they are counted in the `<名前なし・タイムアウト>` row).
- Handles of protected processes cannot be duplicated, so `--pid` shows only the per-type counts for them.
