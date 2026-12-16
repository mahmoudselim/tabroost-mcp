# Tabroost for Claude Code and other MCP tools

**Windows only.** This needs the Tabroost browser extension and its free Windows helper.

Tabroost frees browser memory before a local AI model, a render or another heavy job starts. This repository holds the Claude Code plugin and the MCP server bundle (`.mcpb`). The helper and the extension are installed from [ohteq.com/tabroost](https://ohteq.com/tabroost/).

## What your AI tool gets

Five MCP tools:

| Tool | What it does |
|---|---|
| `memory_status` | Reads free RAM, reserved memory, the browser's share and the AI jobs that run |
| `free_memory` | Asks Tabroost once to free browser memory now |
| `job_start` | Tells Tabroost a heavy job is starting. If the job does not fit, the answer is `go: false` and the job waits in line |
| `job_report` | Tells Tabroost the status of a heavy job, or answers its memory notice |
| `job_end` | Tells Tabroost the job is done |

For a job that loads a model on the graphics card, `job_start` also takes `need_vram_gb`. Tabroost shows GPU memory and holds the job until the card has room. It does not free GPU memory.

## What you need first

1. Windows.
2. The Tabroost extension in Chrome, Edge, Brave, Opera or Vivaldi.
3. The Tabroost helper, installed by Tabroost Setup from [ohteq.com/tabroost](https://ohteq.com/tabroost/).

## Install in Claude Code

```
/plugin marketplace add mahmoudselim/tabroost-mcp
/plugin install tabroost@ohteq
```

The plugin starts the helper you installed. It adds the five tools, a skill that tells Claude when to use them, and two hooks that stay silent unless memory is tight while a heavy job runs.

## Install in Claude Desktop or another MCP app

Download `tabroost-<version>.mcpb` from [Releases](https://github.com/mahmoudselim/tabroost-mcp/releases) and open it. The bundle holds the helper program, so it works on its own with the extension.

## Plans

Unloading idle tabs is free. Some helper features, such as trimming the tabs that stay loaded and the waiting line panel, need Pro. Pro is free for 7 days when the helper first connects. See [ohteq.com/tabroost](https://ohteq.com/tabroost/#plans).

## Privacy

The tools give your AI tool memory numbers and the names of running programs or jobs. They never give a tab's title or address. Nothing is sent to a server by these tools. Full policy: [ohteq.com/privacy](https://ohteq.com/privacy).

## Support

Please email support@ohteq.com instead of opening a GitHub issue.

Made by OhTeq.
