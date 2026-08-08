# winhandles
[![日本語](https://img.shields.io/badge/lang-日本語-red)](README.md)
[![English](https://img.shields.io/badge/lang-English-blue)](README.en.md)
[![Release](https://img.shields.io/github/v/release/aviscaerulea/winhandles)](https://github.com/aviscaerulea/winhandles/releases/latest)
[![License](https://img.shields.io/github/license/aviscaerulea/winhandles)](LICENSE)
[![Build](https://github.com/aviscaerulea/winhandles/actions/workflows/release.yml/badge.svg)](https://github.com/aviscaerulea/winhandles/actions/workflows/release.yml)

A CLI tool that investigates and reports system-wide Windows handle consumption per process.
Use it to identify the process responsible when Task Manager's "Handles" count grows abnormally.

## Features

- Aggregate handles per process and show them sorted by consumption
- Show a breakdown of handles by type (File, Key, Event, Thread, etc.)
- Show detailed handles for a given PID, including object names
- Analyze the System process's (PID 4) handles by path to investigate kernel-driver causes

## Installation

### Requirements

- Windows 10/11 (x64)
- Must be run with administrator privileges. Running without them exits with an error.
  (`--help` can be shown without administrator privileges.)

### Steps

Place the built `winhandles.exe` in any directory and add it to PATH.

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
```

## Limitations

- Redirecting output to a file or pipe results in empty content. Check the output shown
  directly on the console screen instead.
- Some special handles, such as named pipes, can take time to resolve their names. When
  resolution times out, the name field is left blank or shown as `<timeout>`.
- If the tool cannot obtain the required privilege for a process, it shows a warning and
  skips that process's handles.

## Build

Requires Visual Studio 2022 or Build Tools for Visual Studio 2022 (x64), Task
(a task runner), and PowerShell 7.

```
task build
```

The build output is written to `out/winhandles.exe`.
