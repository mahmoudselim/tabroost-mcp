<h1 align="center">Tabroost for Claude Code and MCP tools</h1>

<p align="center"><b>Your AI agent can ask the browser for RAM before it starts a local model or a render.</b></p>

<p align="center">
  <img alt="Windows only" src="https://img.shields.io/badge/helper-Windows%20only-0078D6">
  <img alt="MCP server" src="https://img.shields.io/badge/MCP-5%20tools-6E56CF">
  <img alt="Claude Code plugin" src="https://img.shields.io/badge/Claude%20Code-plugin-D97757">
  <img alt="Free to start" src="https://img.shields.io/badge/unloading-free-2EA44F">
</p>

<p align="center">
  <img src="assets/tour.gif" alt="Tabroost tour: free up RAM, AI mode, AI tools ask for memory, heavy jobs, the live window" width="800">
</p>

**Windows only.** This needs the Tabroost browser extension and its free Windows helper, from [ohteq.com/tabroost](https://ohteq.com/tabroost/).

## The problem

You run Ollama, LM Studio, ComfyUI or Wan2GP next to a browser with many tabs. The model needs RAM that the browser holds. The load fails, or Windows says the page file is too small. Today an AI coding agent cannot see this before it starts the job.

## What Tabroost does

- **Unloads the tabs you are not using** when a local AI app or a heavy job starts. The tabs stay in the tab bar and load again when you click them.
- **Lets your AI tool ask first.** Claude Code and other MCP tools tell Tabroost before a heavy job, with the free RAM it needs.
- **Makes a second heavy job wait.** When a job does not fit, `job_start` answers `go: false` and the job waits until there is room.
- **Shows you what happened.** A live window shows browser memory, the AI job and free RAM against the target.

## How it works

```mermaid
flowchart LR
    A["AI tool<br/>Claude Code, Claude Desktop,<br/>other MCP apps"] -- "job_start<br/>needs 10 GB free" --> H["Tabroost helper<br/>Windows, on your PC"]
    W["Local AI app starts<br/>Ollama, LM Studio, ComfyUI"] -. "seen by the helper" .-> H
    H -- "free memory" --> E["Tabroost extension<br/>Chrome, Edge, Brave,<br/>Opera, Vivaldi"]
    E -- "unloads idle tabs" --> R["More free RAM"]
    R -- "go: true" --> J["The job runs"]
    J -- "job_end" --> H
```

The helper never touches the browser itself. It passes the request to the extension, which applies your rules, then reports the real free RAM back to the AI tool.

## A real example

<p align="center">
  <img src="assets/real-use.gif" alt="Claude Code starts a Wan2GP job through Tabroost, the live window shows the job, memory gets tight, Claude reports the job is its own" width="800">
</p>

During a long Wan2GP video render on the maker's PC, a Claude Code session:

1. Called `job_start` for the Wan2GP job before it began.
2. Ran the render while the Tabroost live window showed the job.
3. When memory got tight, Tabroost asked the AI tools about the job. Claude answered with `job_report`: the job is its own and has about 10 minutes left.
4. Tabroost kept browser memory free for it until the render ended.

The numbers in these pictures are from one PC during one render. Your numbers will differ.

## The 5 tools

| Tool | What it does |
|---|---|
| `memory_status` | Reads free RAM, reserved memory, the browser's share and the AI jobs that run |
| `free_memory` | Asks Tabroost once to free browser memory now |
| `job_start` | Tells Tabroost a heavy job is starting. If the job does not fit, the answer is `go: false` and the job waits in line |
| `job_report` | Tells Tabroost the status of a heavy job, or answers its memory notice |
| `job_end` | Tells Tabroost the job is done |

For a job that loads a model on the graphics card, `job_start` also takes `need_vram_gb`. Tabroost holds the job until the card has room. **It does not free GPU memory.**

## Install

**What you need first**

1. Windows.
2. The Tabroost extension in Chrome, Edge, Brave, Opera or Vivaldi.
3. The Tabroost helper, installed by Tabroost Setup from [ohteq.com/tabroost](https://ohteq.com/tabroost/).

**Claude Code**

```
/plugin marketplace add mahmoudselim/tabroost-mcp
/plugin install tabroost@ohteq
```

The plugin starts the helper you installed. It adds the 5 tools, a skill that tells Claude when to use them, and two hooks that stay silent unless memory is tight while a heavy job runs.

**Claude Desktop or another MCP app**

Download `tabroost-<version>.mcpb` from [Releases](https://github.com/mahmoudselim/tabroost-mcp/releases) and open it. The bundle holds the helper program, so it works with the extension on its own.

## Good to know

- The helper reacts in 1 to 3 seconds when it sees an AI app start. A request from an AI tool can take up to about 30 seconds to be picked up when no Tabroost window is open.
- A model that loads very fast can still fill RAM before the tabs are unloaded. Asking first with `job_start` gives Tabroost time to make room before the load.
- Tabroost cannot free memory that a busy program holds.
- On Mac and Linux the extension still unloads idle tabs. The helper, the AI tools and trimming are Windows only for now.

## Plans

Unloading idle tabs is free. Some helper features, such as trimming the tabs that stay loaded, need Pro. Pro is free for 7 days when the helper first connects, no card needed. See [ohteq.com/tabroost](https://ohteq.com/tabroost/#plans).

## Privacy

The tools give your AI tool memory numbers and the names of running programs or jobs. They never give a tab's title or address. Nothing is sent to a server by these tools. Full policy: [ohteq.com/privacy](https://ohteq.com/privacy).

## Support

Please email support@ohteq.com instead of opening a GitHub issue.

## Licence

The files in this repository are under the [MIT licence](LICENSE) (scope in [NOTICE](NOTICE)). The Tabroost helper program inside the `.mcpb` release and the browser extension are not open source. They follow the [ohteq.com terms](https://ohteq.com/terms).

Made by OhTeq.
