---
name: memory
description: Use before you start a local AI model, a video render or another memory-heavy job on this PC, and when a Tabroost memory notice appears. Tells Tabroost about the job so it frees browser memory and keeps it free while the job runs.
---

# Tabroost memory

Tabroost frees browser memory for heavy jobs on this PC. It unloads the tabs that are not in use and trims the rest. It closes no program.

## Before a heavy job

1. Call `job_start` with a short `name` and `need_gb`, the free RAM the job needs. Use a word from the program's or script's name, so Tabroost can also measure the job. Give `max_minutes` when you know how long the job runs. When the job loads a model onto the graphics card, also give `need_vram_gb`, the GPU memory it needs. Tabroost cannot free GPU memory. It makes the job wait until the card has room.
2. Read `go` in the answer.
   - `go: true`: start the job now.
   - `go: false`: do not start the job. See "When the answer is go false".
   - No `go` in the answer: the helper is an older one. Read `reached` and decide yourself.
3. Call `job_end` with the same name when the job is done or has failed. The next job in the line starts only after this call.

A job that runs as many short processes, one after another, is still one job. Call `job_start` once before the first and `job_end` after the last.

## When the answer is go false

Read `reason`.

- `busy`: another heavy job runs, and both do not fit in memory. Your job now waits in Tabroost's line. `waitingFor` names the jobs in the way, and `place` is your place in the line.
  1. Run the command in `waitCommand` as a background command. It ends when your turn has come.
  2. Do other work, or tell the user that the job waits and for which job. Do not guess a time and do not poll.
  3. When the command ends with exit code 0, start the job. Tabroost has already recorded it as running, so do not call `job_start` again.
  4. With exit code 1, the wait ran out or memory is still low. Tell the user, or run the command again.
- `low_memory`: no declared job is in the way, but programs that no tool declared hold the memory. `holders` names them. Your job waits in the line for that memory. Do the same four steps as for `busy`: the command in `waitCommand` ends when the RAM is free. Do not write your own loop that watches a process or the free RAM.
- `too_big`: the job needs more RAM than the PC has. Use a smaller model or setting.

If you cannot run a background command, call `memory_status` now and then. Its answer carries `yourTurn` when your job may start. Then call `job_start` again.

Call `job_start` with `start_anyway: true` only when the user tells you to start in spite of the answer. Call `job_end` for a job that waits when you no longer want to run it.

## When a Tabroost line notice appears

The notice names jobs that waited and may start now. If one is yours, call `job_start` for it again and start it on `go: true`. If none is yours, do nothing.

## When a Tabroost memory notice appears

The notice names the heavy jobs that run while memory is tight.

- If you started one of them, call `job_report` with its `name`, its `status` (`running`, `finishing`, `done` or `stuck`), `need_gb` and `minutes_left` when you know them.
- If none is yours, do nothing.
- Do not stop, restart or change a job because of the notice.

## To look only

Call `memory_status`. It changes nothing. It gives free RAM, reserved memory, the browser's share and the heavy jobs that run, and the jobs that wait in the line.

## When the user asks to queue a job

The user may say "add this to the queue" or "run it after the current job". Tabroost has a line for that. Call `job_start` for the job. On `go: false`, run `waitCommand` in the background. Do not answer that Tabroost has no queue.

## Limits

- Tabroost gives numbers and program names only. It never gives a tab's title or address.
- A one-time request with no job is `free_memory` with `need_gb`.
