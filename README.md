# Tools for AI agents, and for getting things done without one

Small, sharp command-line and MCP tools. Most wire straight into an agent
(Claude Code, Cursor, Codex); a few just run on their own. What they share:
they work locally, need no API keys, and keep your data on your machine.

I build these mostly for the fun of it; for my own workflows, released once
they turn out useful enough that someone else might want them too.

Browse them all at [mikkoparkkola.github.io](https://mikkoparkkola.github.io).

## For AI agents

| Tool | License | Platform | What it does |
|------|---------|----------|--------------|
| [mcp-gateway](https://github.com/MikkoParkkola/mcp-gateway) | `PolyForm-NC` | macOS, Linux, Windows | Puts one endpoint in front of unlimited MCP servers and keeps the size of the tool definitions flat however many you add. About 90% smaller on a 100-tool stack ([modeled](https://github.com/MikkoParkkola/mcp-gateway/blob/main/docs/BENCHMARKS.md)). |
| [trvl](https://github.com/MikkoParkkola/trvl) | `PolyForm-NC` | macOS, Linux, Windows | Travel search across flights, hotels, trains, buses, ferries, and cars, with price alerts. One natural-language `travel` tool, no personal API key for the default search. |
| [nab](https://github.com/MikkoParkkola/nab) | `AGPL-3.0` | macOS, Linux, Windows | Any URL in, structured text an LLM can use out: web pages, documents, feeds, pictures, audio and video. Few tokens, on your own machine. Uses your browser logins and screens pages for hidden instructions. |
| [axterminator](https://github.com/MikkoParkkola/axterminator) | `PolyForm-NC` | macOS | Eyes and hands for macOS agents: 30 tools for background GUI control, plus audio and camera capture. |
| [glyphdown](https://github.com/MikkoParkkola/glyphdown) | `PolyForm-NC` | macOS, Linux | Cuts Claude Code token cost by compressing tool output and deduping context, all on device. Stacks on prompt caching. |
| [anti-ai-tell](https://github.com/MikkoParkkola/anti-ai-tell) | `MIT` | Any AI client | Keeps AI-assisted writing from reading like a bot, with prompt rules, a linter, and a checklist. |

## Run on their own, no AI required

| Tool | License | Platform | What it does |
|------|---------|----------|--------------|
| [nowifi](https://github.com/MikkoParkkola/nowifi) | `AGPL-3.0` | macOS, Linux | Stuck behind a hotel or airport wifi login? One command clears it with 27 techniques, and restores your network on Ctrl+C. |
| [translate-browser-extension](https://github.com/MikkoParkkola/translate-browser-extension) | `GPL-3.0-or-later` | Chrome, Firefox | Full-page translation that reaches the dynamically loaded content other translators skip. An optional on-device model keeps the text in your browser. |

**On licensing.** The tools marked PolyForm Noncommercial are free for personal
and non-commercial use. If a company uses one to make money or save money, a
commercial license funds the work that keeps it going, which only seems fair.
nab is AGPL-3.0 from version 0.16.0: use it for anything, commercial use
included, and share the source if you pass it on or run a changed version for
others over a network. Earlier versions keep their licences. mcp-gateway releases before 4.0 also contain a small set of
MIT-licensed files. The rest use MIT, GPL, and AGPL; use them as those licenses
allow.

## On the web

Not everything is a download. [**fupit**](https://fupit.com) shows where the
climate stays livable: projections for any place on Earth, year by year to
2100, with every number traceable to public climate science. No install, just
open it. [Source](https://github.com/MikkoParkkola/climate), AGPL-3.0.

## Install

Homebrew, for the binaries:

```bash
brew tap MikkoParkkola/tap
brew trust --tap MikkoParkkola/tap   # Homebrew 6.0+
brew install trvl mcp-gateway nab nowifi
```

`axterminator` is macOS-only. After the same first two lines:

```bash
brew install axterminator
```

Some tools ship as Claude Code plugins instead. Add the marketplace once, then install any of them:

```bash
claude plugin marketplace add MikkoParkkola/claude-marketplace
claude plugin install glyphdown   # or: nab, trvl, anti-ai-tell
```

**Or let your agent do it.** Point Claude Code, Cursor, Windsurf, or Codex at a repo:

> Read https://github.com/MikkoParkkola/trvl and install it for me.

Swap the URL for any tool above. The agent reads the README, installs the
binary, wires up the connection, and verifies it. Usually under a minute.

To put `mcp-gateway` in front of everything, add this to your client:

```json
{ "mcpServers": { "gateway": { "type": "http", "url": "http://localhost:39400/mcp" } } }
```

[Homebrew tap](https://github.com/MikkoParkkola/homebrew-tap)
