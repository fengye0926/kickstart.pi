# Install billion-context for pi

[billion-context](https://github.com/ranxianglei/billion-context) compresses what pi sends to the model. It runs a local proxy inside pi and rebuilds every outbound request from live blocks plus summaries, so a conversation that ran for days still sends a bounded context instead of the whole transcript. On image-heavy work it also folds away tool results you have already used and re-encodes large images on the way out.

This is the lever for sessions that burn tokens without doing more work: one 2,070-step design-to-code session in another agent CLI read 167 images totalling ~13 MB, and with no compression layer every later turn re-sent that history. rtk shrinks individual shell outputs; billion-context shrinks the conversation that carries them.

## Install

```bash
pi install npm:billion-context
```

This adds the extension to your global pi settings (`~/.pi/agent/settings.json`). The package ships a pi extension entry (`pi.extensions` → `dist/agent/billion-context.js`), so pi loads it on startup and it starts and owns its own local proxy on a self-managed port — no launcher command, no environment variables, no base-URL edits, and no separate `bili` CLI install.

To try it without installing permanently:

```bash
pi -e npm:billion-context
```

> Install at the **global** level: compression should cover every project, and a session is a session wherever it runs.

## Configure

On first start the extension seeds an empty template at `~/.config/billion-context/billion-context.json` (`{ "providers": {} }`) and never overwrites an existing file. Every key is optional; anything unset falls through to the built-in default.

The recommended configuration — only the keys that differ from the built-in defaults:

```json
{
  "compress": {
    "modelContextLimit": 220000,
    "minPressureBenefitTokens": 30000,
    "outputSteering": { "enabled": true, "verbosityLevel": 0 }
  },
  "pi": { "subagents": false }
}
```

- **`compress.modelContextLimit: 220000`** — the window the engine bills its usage ratio against, and the hard preflight wall: a payload above it is folded before forwarding, and if folding cannot bring it under, the request fails fast instead of going upstream. It is also the fallback window for models the proxy cannot look up (gateway and relay ids are opaque to it), so routed models run on this number unless you declare per-route windows. `220000` sits well under a modern native window (1M on DeepSeek-V4.1-Flash): a deliberate cost/latency ceiling that buys small requests at the price of mid-task folding on a very large read. If you would rather keep day-to-day context small *and* let one big read burst, set this to the native window and lower `maxContextLimit` instead.
- **`compress.minPressureBenefitTokens: 30000`** — once usage sits above `maxContextLimit` the proxy is in its pressure band, which bypasses the growth gate; with the default floor of `max(5000, window × 1%)` a route whose meter reads high folds a few thousand tokens, dips under the line, and is pushed straight back over it. This floor makes a pressure fold wait until one batch is worth doing (sub-floor nudges are logged as suppressed; the emergency truncation threshold stays as the safety valve). It only bites inside the band, so drop the key unless you see that churn.
- **`compress.outputSteering`** — output-side compression, which is where the tokens cost the most because they are billed as they stream. `verbosityLevel: 0` adds no wording at all and leaves only effort routing on: on a mechanical continuation (a clean tool result, no error, no fresh user signal) an effort field the client already sent is clamped toward its minimum, while a turn with real work in it keeps its budget. Raise `verbosityLevel` to 1–4 to append a conciseness directive at the tail of the system prompt (level 2 is the built-in default), where it does not shift earlier bytes and bust the prefix cache. Set `effortRouting: false` to keep the wording lever only, or drop the block to turn both off.
- **`pi.subagents: false`** — this setup installs [pi-subagents](installation-subagents.md), and two subagent implementations must not register tool surfaces side by side. billion-context ships its own `acp_delegate` trio and stands down automatically when a user-scope pi-subagents install is present; this key makes the intent explicit. Skip it if you don't use pi-subagents.

Everything else is left out because the default already fits, and an absent key always means "default" — there is nothing to hard-code:

- **`providers: {}`** — no per-route recipes until you route through a gateway or relay.
- **`imageRescale: true`** — outbound copy only: an image whose longest edge exceeds 1600 px or whose base64 body exceeds 100 KB is re-encoded fit-inside, and a re-encode that saves under 20% is discarded. Session storage keeps the original bytes, so `acp_read_original_image` still returns full resolution. Set `false` only if you need the original pixels on the wire.
- **`compress.maxContextLimit: "75%"`** — the ceiling folding keeps the outbound context under: three quarters of the resolved window (165k here).
- **`compress.nudgeGrowthTokens: 50000`** — folding triggers on growth, not on absolute window position, so the first soft fold fires about 50k tokens past the boot content. Write it only when you want a different step, and keep the step small relative to the smallest window you route to — a step larger than the window makes the mass trigger unreachable.
- **`compress.absorb`** — off unless enabled. Add `"absorb": { "enabled": true, "mediaOnly": true }` to distill large tool results at result time (the abstract replaces the result, the original stays in the content store; image bytes are exempt from `minToolTokens`, which is what makes it fit the design-screenshot loop). It costs a forced tool call per large result, so give it a `contextThresholdPct` if you only want it in long sessions.

Then turn pi's own auto-compaction off in `~/.pi/agent/settings.json`:

```json
{
  "compaction": { "enabled": false }
}
```

Two compressors, one history: billion-context rebuilds each request itself, while pi's auto-compaction rewrites the stored transcript at its own threshold. When native compaction fires, the proxy sees a wholesale history replacement — it archives the blocks it was folding and pauses compression for that session until the histories realign. Manual `/compact` still works; you just don't want the automatic pass racing the proxy. The stored session file is unaffected either way: compression is wire-side, so pi's history on disk keeps growing even as the model sees less (start a new session when a very long one gets heavy).

> Routing through a gateway (magpie, an account pool, a relay)? Keep billion-context in front of the gateway and declare each routed model's window under `providers.<origin>.models.<name>.context` — otherwise every routed model runs on `compress.modelContextLimit`.

## Verify

`pi list` shows the package. A fresh session prints the context-management notice, and `/acp` shows live counters — resolved window, current context, folds, tokens saved. `/acp-cache` reconciles prompt-cache hits for the session, and `/acp-rule` keeps persistent rules for it.

Logs and state:

- `~/.local/state/billion-context/bili.log` — per-request log, rotates at 10 MB
- `~/.local/share/billion-context/` — compression state per session, grows over time

## Activate

Restart pi, or run `/reload` in the current session.

## Uninstall

```bash
pi uninstall npm:billion-context
```

The extension is removed from `~/.pi/agent/settings.json`; model traffic goes direct again immediately. Remove `~/.config/billion-context/`, `~/.local/share/billion-context/`, and `~/.local/state/billion-context/` for a clean slate, and delete `"compaction": { "enabled": false }` if you want pi's automatic compaction back.

## Scope

The compression is wire-side: pi's session files, subagent transcripts, and rendered TUI output are unchanged. It does not shrink a design image before pi reads it — that is the reader's job — but it does stop one already-read image from being re-sent on every later turn.
