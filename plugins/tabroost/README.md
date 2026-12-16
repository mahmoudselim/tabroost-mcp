# Tabroost plugin for Claude Code

Lets Claude ask Tabroost for browser memory before a local AI model or a render, and report its heavy jobs.

## What it adds

- The Tabroost MCP server, with the tools `memory_status`, `free_memory`, `job_start`, `job_report` and `job_end`.
- Two hooks that run `tabroost-helper hook`. They stay silent unless memory is tight while a heavy job runs. They also stay silent when the helper is not installed. Then they ask Claude if the job is its own.
- One skill, `tabroost:memory`, that tells Claude when to use the tools.
- A waiting line for heavy jobs, with helper 0.6.0 or newer. When a job does not fit in memory, because another job runs or a program holds the RAM, `job_start` answers `go: false`. Claude then runs `tabroost-helper wait --job <name>` in the background, and that command ends when the first job is done.

## What you need first

- Windows.
- The Tabroost browser extension.
- The Tabroost helper, installed by Tabroost Setup. The plugin starts the helper from `%LOCALAPPDATA%\Programs\Tabroost\tabroost-helper.exe`.

## Install

```
/plugin marketplace add mahmoudselim/tabroost-mcp
/plugin install tabroost@ohteq
```

## Privacy

The plugin gives Claude memory numbers and the names of running programs or jobs. It never gives a tab's title or address. Nothing is sent to a server by Tabroost.
