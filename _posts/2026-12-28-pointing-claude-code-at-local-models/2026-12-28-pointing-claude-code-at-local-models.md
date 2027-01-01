---
layout: post
title: "Pointing Claude Code at Local Models in VS Code."
author: Prashant Shrestha
date: 2026-12-28 14:18:14 -400
categories: ai
tags: ai claude-code local-models llm mlx
---

Running a model on your own machine and pointing Claude Code at it keeps your code and prompts off the cloud. You spin up an OpenAI- or Anthropic-compatible server locally, then tell Claude Code where to find it.

## The setup

For this example I am running an MLX-based server (`omlx`) that exposes an Anthropic-compatible API at `http://127.0.0.1:8000`. Claude Code reads its endpoint and model choices from `~/.claude/settings.json`. The keys that matter:

- `ANTHROPIC_BASE_URL` — base URL of the local server.
- `ANTHROPIC_AUTH_TOKEN` — the token your local server expects, if any.
- `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, `ANTHROPIC_DEFAULT_HAIKU_MODEL` — which local model to use for each tier.
- `API_TIMEOUT_MS` — raise this, since local inference is slower.
- `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` — stops Claude Code from phoning home for telemetry and the like.

## Example configuration

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://127.0.0.1:8000",
    "ANTHROPIC_AUTH_TOKEN": "sk-omlx-GOAzRun2FyJdY4KJ1o6778wP",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "Qwen4-35B-A3B-Uncensored-MLX-oQ4e-MTP",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "Qwen4-35B-A3B-Uncensored-MLX-oQ4e-MTP",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "Adaptive-Looped-Qwen4-35B-A3B-4bit-MLX",
    "API_TIMEOUT_MS": "3000000",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  }
}
```

Drop this into `~/.claude/settings.json` (back up your existing one first, e.g. `cp ~/.claude/settings.json ~/.claude/settings.json.bak`).

## How it works

1. Start your local model server and confirm it is listening on `127.0.0.1:8000`.
2. Update `~/.claude/settings.json` with the block above, adjusting the model names to whatever you have loaded locally.
3. Launch `claude` (or the VS Code extension). It will now route all requests to your local server instead of Anthropic's cloud.

Once it's wired up, here's what you'll see — Claude Code running against your local model instead of Anthropic's cloud.

{% include lightcase.html name="Screenshot 2027-01-01 at 14.16.32.png" alt="Claude Code model list served by the local server" local="true" %}

And here's an example prompt answered entirely by the local model:

{% include lightcase.html name="Screenshot 2027-01-01 at 14.18.33.png" alt="Example prompt answered by the local model" local="true" %}

## Tips

- **Match model names exactly.** The values of the `ANTHROPIC_DEFAULT_*_MODEL` keys must match the model identifiers your server reports. A mismatch usually surfaces as a "model not found" error.
- **Raise the timeout.** Local inference is slower than the cloud; `API_TIMEOUT_MS` of a few million milliseconds keeps long generations from being cut off.
- **Disable non-essential traffic** with `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` so Claude Code does not phone home for things like telemetry.
- **Keep a backup.** Save your cloud configuration somewhere so you can switch back by swapping the file.

## Switching back

To go back to the cloud, restore your original settings file:

```bash
cp ~/.claude/settings.json.bak ~/.claude/settings.json
```

:smirk: