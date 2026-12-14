# narcolepsy

> The chat falls asleep in seconds and wakes up in seconds — and forgets nothing.

**narcolepsy** is an OpenCode v2 plugin for local llama.cpp. Whenever several chat sessions share
one GPU (main chat, subagents, extra tabs) or unrelated GPU jobs want the cards, every slot
handover costs llama.cpp a full context re-prefill: minutes on a 100k-token window. The plugin
parks a session's KV cache on disk and restores it on return — waking up, not being reborn. The same
mechanism hands the whole GPU pool over to AI-driven generation waves: the chat sleeps while the
cards work.

## How it works

- The plugin watches chat requests through OpenCode hooks and knows which llama.cpp slot serves them.
- Before a slot goes to someone else, the session's KV is saved to a dump (`POST /slots/<id>?action=save`);
  on return it is restored into a slot (`action=restore`). Fully automatic — not the AI's will.
- Heavy GPU work is orchestrated as **waves** — the next section.

## GPU waves

Diffusion content generation (images, video, audio) wants the whole GPU pool — but the chat model
lives on it. The alternatives were always bad: squeeze each generation into leftover VRAM, or
restart the server and lose the conversation.

A wave is the third option, and it is aimed straight at the agent: **AI-driven parallel generation
on a GPU pool, without killing the chat.**

1. The chat's AI queues work as plain shell commands (`job_add {command, cards}`) — an `sd-cli`
   render, a ComfyUI run, a python script; each declares how many cards it physically needs.
2. `wave_launch`: every session's KV is parked, the chat model is unloaded (`/models/unload`) —
   the whole pool is free.
3. Jobs run in parallel, each bound to exclusive cards (`CUDA_VISIBLE_DEVICES` or analog); a job
   that cannot get its cards waits FIFO. Output streams into the plugin log, each job gets a
   verdict (exit code, duration).
4. The model loads back, sessions restore their KV — the chat wakes up mid-sentence, minutes of
   re-prefill saved.

So "run these forty upscales across all four cards" is one agent decision: four queued items and
one blocking launch. The AI sees the GPU farm as a tool call, not as a reason to restart things.
Waves also run without KV (a box with an external LLM): a pure AI-driven GPU job pool.

## Requirements

- **OpenCode v2** (tested on v2.4.3) — the plugin is attached via a `plugins` entry.
- **llama-server** (llama.cpp, tested on b13220) serving its admin API on the same port
  (`/slots`, `/props`, `/models/load`, `/models/unload`), launched with:
  - `--slot-save-path DIR` — hard requirement for KV parking: the server itself writes and reads the
    dumps. The plugin's `dumpDir` must equal `DIR` (a config-side policy; the server exposes it nowhere).
  - `--parallel N`, N ≥ 2 — the slot router. With a single slot waves still work, but every second
    chat session starts cold.
  - `--kv-unified` — required for one large shared context: otherwise `n_ctx` is statically split
    across slots and a big session does not fit next to the others.
- Linux (for the wave control socket).

## Configuration

One channel — the `plugins` entry of `opencode.jsonc`:

```jsonc
"plugins": [
  {
    "package": "./plugin/narcolepsy",
    "options": {
      "serverUrl": "http://127.0.0.1:8080",   // llama-server root, no /v1 — required for KV
      "dumpDir": "/tmp/kv-cache",             // = llama --slot-save-path — required for KV
      "stateDir": "~/.local/share/opencode/narcolepsy", // log, manifest, queue, socket
      "kv": true,                             // KV parking (hooks, save/restore)
      "waves": true,                          // job queue, gpu_wave tool, control socket
      "providerID": "llamacpp",               // the chat provider in OpenCode (attribution)
      "waveCards": 4,                         // GPU pool size for waves (default: auto-detected from the bound devices of the detected backend)
      "logLevel": "info",
      "logMaxBytes": 2097152,                 // narcolepsy.log rotation
      "jobLogMaxBytes": 262144                // per-job output cap in the shared log
    }
  }
]
```

No `serverUrl`+`dumpDir` → KV silently switches itself off and only waves remain (a pure job pool,
for a box without llama or with an external LLM). `waves: false` → no tool, no socket, KV hooks only.
`NARCOLEPSY_*` environment variables override any option (dev hatch).

## Installation

```sh
mkdir -p ~/.config/opencode/plugin/narcolepsy
cp index.ts ~/.config/opencode/plugin/narcolepsy/index.ts
```

The plugin file is self-contained (no external dependencies). Put `bin/narcolepsyctl` somewhere on
`PATH` if you want the terminal client (needs `jq` and `nc -U`).

## What the consumer sees

- In the chat — the `gpu_wave` tool: `wave_status`, `job_list`, `job_add {command, cards?, label?, cwd?, env?}`,
  `job_clear`, `wave_launch {force?}` (blocks until the whole wave, incl. model reload, is done), `wave_abort`.
- In the terminal — `bin/narcolepsyctl status|add '<cmd>'|list|clear|wave|interrupt`.
- One log: `stateDir/narcolepsy.log`; job output is merged into it prefixed `wave#<id> <label>`.

## Limitations

- KV dumps belong to a concrete llama-server and model configuration: a dump taken under a different
  build/context does not come back (the fallback is a cold prefill; nothing is lost).
- A wave is a pet of the OpenCode process: kill OpenCode and the running jobs die with it.
- No security: the llama-server admin API and the unix socket assume a local trusted machine.

## License

Released under the MIT License — see [LICENSE](LICENSE).
