# MCP Playground

> **Describe a tool. Get a working MCP server. Try it in your browser in 10 seconds.**
> 一句话描述一个工具，10 秒得到一个能用的 MCP server，直接在浏览器里试。

**Live demo: https://sunwen1983.github.io/mcplayground/ — Open the link. No install.**

## What it is / 这是什么

MCP Playground turns one sentence into a working MCP server — and lets you call it live in the browser, with zero setup. No install, no key needed to try the built-in samples.

一句话变成一个能用的 MCP server，还能在浏览器里当场调用。内置示例不用 key、不用安装，打开链接就能玩。

## Try it / 试一试

1. Open the [live demo](https://sunwen1983.github.io/mcplayground/).
2. Type one sentence — or tap an example chip (calculator, currency converter, todo list, dice roller, password generator).
3. Call the tool in the built-in MCP client panel and see the JSON result instantly.

No key needed for the 5 built-in sample servers. Bring your own key (BYOM) to generate new tools.

内置 5 个示例 server 不用 key 就能玩；自带 key（BYOM）可以生成新工具。

## How it works / 工作原理

**Describe → Generate → Try → Download → Run behind mcpgate**

- **Describe** — one sentence describing the tool you want.
- **Generate** — one LLM call (BYOM, OpenAI-compatible API, DeepSeek by default) returns a tool spec plus a JavaScript implementation.
- **Try** — the generated server runs in a sandboxed Web Worker; the built-in MCP client panel renders a call form from the tool's schema.
- **Download** — export the server as a runnable Python FastMCP file, plus a ready-to-paste mcpgate backend config snippet.
- **Run behind mcpgate** — serve it in production with [mcpgate](https://github.com/sunwen1983/mcpgate), the production gateway for MCP servers.

## Honest scope / 能力边界

M1 tools are simple pure functions — no network access yet. Generation needs your own API key; the built-in samples work without one.

M1 阶段的工具是简单的纯函数，暂无网络能力。生成新工具需要你自己的 API key；内置示例不需要。

## Safety / 安全

- Generated code runs only in a sandboxed Web Worker — never `eval` on the main thread.
- Your API key is stored in `localStorage` only and never leaves your browser.
- Shareable links encode the tool spec in the URL hash — the server is reproduced from the link alone.

## Run it yourself / 本地运行

It's a single static file. Serve the folder or just open `index.html` in a browser:

```bash
npx serve .
```

## License

MIT — see [LICENSE](LICENSE).
