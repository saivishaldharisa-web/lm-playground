# LLM Playground

**Live demo:** https://lm-playground-one.vercel.app

I built this to see what's actually going on when you call an LLM. It's one HTML file that sends real streaming requests to the Groq API from the browser, then shows you the raw request, the model's thinking as it streams, how fast it was, how many tokens it used and why it stopped.

There's no framework, no build step and no dependencies. Open the file and it works. I kept the code plain and commented so it can double as study material.

## Features

| Area | What you get |
|---|---|
| Models | Live model list from `GET /openai/v1/models`, with a small built-in list as a fallback |
| Prompt | System prompt plus a list of user / assistant messages you can add, edit and remove |
| Starter prompt | A few-shot sentiment classifier with two worked examples |
| Parameters | Temperature, max tokens, top P, up to 4 stop sequences |
| Reasoning | Reasoning effort for models that support it (gpt-oss: low / medium / high, Qwen 3: on / off) |
| Web search | Groq's `browser_search` tool, gpt-oss models only, with numbered source cards |
| Streaming | Answer and thinking appear token by token. Stop at any time (`Esc`), and the partial text is kept |
| Prompt analysis | Zero-shot / one-shot / few-shot from the example message pairs, plus chain-of-thought, role and constraints detection |
| Transparency | The exact JSON request sent, and the finish reason explained in plain words |
| Metrics | Time to first token, total time, tokens per second, token usage from the API |
| Token budget | A bar showing thinking tokens vs answer tokens vs your max-tokens limit |
| Rate limit | Tokens left this minute, from `x-ratelimit-remaining-tokens` when the browser is allowed to read it |
| View code | The current request as a `curl` command or a Python script, using `$GROQ_API_KEY` |
| Markdown | Headings, lists, bold, italics, inline code and code blocks, with all HTML escaped first |

## Quick start

1. Get a free API key at [console.groq.com/keys](https://console.groq.com/keys).
2. Open `index.html` in any modern browser (double-clicking it works).
3. Paste the key, pick a model and press **Submit** (or `Ctrl`/`⌘` + `Enter`).

## How it works

```
browser ── POST /openai/v1/chat/completions  { ..., "stream": true } ──▶ api.groq.com
        ◀── data: {chunk}   data: {chunk}   ...   data: [DONE] ─────────
```

1. **`buildBody()`** turns the settings and messages into the request JSON. `modelFeatures()` decides which optional fields the chosen model accepts (`reasoning_effort`, `include_reasoning`, `reasoning_format`, `tools`), so nothing unsupported gets sent.
2. **`submit()`** sends it with `fetch()`, with your key in the `Authorization` header and an `AbortController` attached for the Stop button.
3. **`readEventStream()`** reads the response body as it arrives. Network pieces can cut a line in half, so the unfinished part stays in a buffer until the rest comes in. Each complete `data:` line is parsed as JSON, and `data: [DONE]` ends the stream.
4. **`onChunk()`** adds `delta.content` to the answer and `delta.reasoning` to the thinking panel, collects web pages from `delta.executed_tools`, and picks up `finish_reason` and `usage` (or `x_groq.usage`).
5. **`renderMarkdown()`** escapes every bit of HTML first, then adds its own small set of tags. A reply that contains `<script>` is shown as text and never runs.

Each section of the code starts with a `WHAT THIS DOES` comment.

## Your API key

- You type it in while the page is open. It's only ever sent to `api.groq.com`.
- It's held in memory. If you tick **Remember key in this tab**, it goes into `sessionStorage`, which the browser clears when the tab closes. It never goes into `localStorage`, cookies or a file.
- **View code** always writes `$GROQ_API_KEY` / `os.environ["GROQ_API_KEY"]` and never your actual key.
- Don't commit keys. `.gitignore` already ignores `.env`.

## Deploy

It's a static file, so any static host will work: GitHub Pages, Netlify, Cloudflare Pages or Vercel.

With **Vercel**: push the folder to a repository, go to [vercel.com/new](https://vercel.com/new), import it and deploy. You don't need a framework preset or build command. (Or run `npx vercel` inside the folder.)

## Limits

- Only the `openai/gpt-oss` models can use web search (Groq's `browser_search` tool).
- gpt-oss models always think. The thinking tokens count against **Max tokens**, so a small limit can use up the budget before the answer starts. The playground defaults to `reasoning_effort: "low"` for that reason.
- **Tokens left this minute** only works if Groq lets the browser read the `x-ratelimit-remaining-tokens` header (CORS). If it doesn't, the panel tells you.
- Groq changes its models often. The live list stays current, but the fallback list and the per-model rules in `modelFeatures()` may need updating over time.
- Prompt analysis uses simple text patterns. It's a teaching hint, not a judge.
- Your key sits in a browser tab, so use this for learning and experiments, not as a public app that holds a shared key.

## License

[MIT](LICENSE) © 2026 Sai Vishal Dharisa

Inspired by srivathsa12/llm-playground (MIT).
