# Voodle MCP server and plugins

Make narrated whiteboard and explainer videos from Claude, ChatGPT, Codex, Cursor or any MCP client.

[Voodle Studio](https://voodle.studio) is an AI whiteboard animation maker: it turns an idea, a script, a PDF, a Word or PowerPoint file, a web page or your own pictures into a narrated video (MP4), with an animated drawing hand, 30 art styles, AI voices and captions. This repository holds the public pieces of its chat integration:

| Path | What it is |
| --- | --- |
| [`voodle-plugin/`](voodle-plugin/) | The Voodle plugin for Claude Code and for OpenAI (ChatGPT and Codex): manifests, four skills and the full setup guide |
| [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) | Claude Code marketplace, so `claude plugin marketplace add voodle-studio/voodle-plugins` works |
| [`.agents/plugins/marketplace.json`](.agents/plugins/marketplace.json) | Codex marketplace, so `codex plugin marketplace add voodle-studio/voodle-plugins` works |
| [`examples/prompts.md`](examples/prompts.md) | Prompts that work well, from a one-line idea to a PDF chapter |
| [`docs/quote-as-ceiling.md`](docs/quote-as-ceiling.md) | How the server lets a model spend credits safely: the quote is a ceiling, not an estimate |

## The server

```
https://mcp.voodle.studio/mcp
```

Remote, streamable HTTP. Sign in with OAuth 2.1 (dynamic client registration and Client ID Metadata Documents both work), or send an API key from [your account](https://voodle.studio/app/account#integrations) as `Authorization: Bearer vdl_live_…`. Every Voodle plan connects, Free included.

## Connect in one minute

**Claude Code**

```bash
claude plugin marketplace add voodle-studio/voodle-plugins
claude plugin install voodle@voodle
# then run /mcp, pick plugin:voodle:voodle and sign in
```

or just the server:

```bash
claude mcp add --transport http voodle https://mcp.voodle.studio/mcp
```

**claude.ai and Claude Desktop:** Settings → Connectors → Add custom connector, name `Voodle`, URL `https://mcp.voodle.studio/mcp`.

**ChatGPT:** Plugins → + → Add custom MCP server, URL `https://mcp.voodle.studio/mcp`, authentication OAuth.

**Codex**

```bash
codex plugin marketplace add voodle-studio/voodle-plugins
```

**Cursor, VS Code, Windsurf and other clients:** add a remote HTTP server with the URL above. For clients that only run local servers, use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "voodle": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.voodle.studio/mcp"]
    }
  }
}
```

Step-by-step guides for each client, API keys and troubleshooting: [`voodle-plugin/README.md`](voodle-plugin/README.md) and [voodle.studio/integrations](https://voodle.studio/integrations/).

## Tools

| Tool | What it does |
| --- | --- |
| `get_generation_options` | Every look, art style, shape, voice, quality and resolution, and which ones your plan has |
| `estimate_cost` | The most a video can cost, checked against your live balance |
| `create_video` | Starts a video, never charging more than `max_credits` |
| `get_job_status` | Progress, then the video link |
| `list_projects`, `get_project`, `get_project_script`, `rename_project`, `delete_project` | Your videos |
| `export_video` | A new MP4 at another resolution (exports are free) |
| `add_scene`, `set_scene_narration`, `generate_picture` | Change a finished whiteboard, photo or mixed video |
| `list_voices`, `list_templates` | Narration voices and story templates |
| `get_account`, `get_credit_history` | Plan, credits and usage |

## Try it

> Make a 6-scene whiteboard video explaining how vaccines train the immune system, for 12-year-olds, in the Sketchnote style, 9:16 for Reels.

The model calls `get_generation_options`, quotes the price with `estimate_cost`, asks you to confirm, then creates the video and follows it until the link is ready (usually 5 to 15 minutes). More in [`examples/prompts.md`](examples/prompts.md).

## Pricing

Making a video spends Voodle credits (a whiteboard slide is 10 credits); exports are free. The Free plan covers short videos with a small "Made with voodle.studio" badge. Plans: [voodle.studio/pricing](https://voodle.studio/pricing/).

## Links

- Website: [voodle.studio](https://voodle.studio)
- Setup guide: [voodle.studio/integrations](https://voodle.studio/integrations/)
- Docs: [voodle.studio/docs](https://voodle.studio/docs/)
- Support: info@voodle.studio
- YouTube: [@voodlestudio](https://youtube.com/@voodlestudio) · X: [@VoodleStudio](https://x.com/VoodleStudio) · LinkedIn: [Voodle Studio](https://www.linkedin.com/company/voodle-studio/)

MIT licensed (the plugin, skills and docs in this repository; the Voodle service has its own terms).
