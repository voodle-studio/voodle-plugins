# Voodle plugin for Claude, ChatGPT and Codex

Create narrated explainer videos with [Voodle](https://voodle.studio) (whiteboard,
photo, mixed, cinematic or documentary) from an idea, a script, a PDF, a Word
or PowerPoint file or a web page, with
every option the website offers; add or change scenes of a finished video; and
check your videos and credits, from chat.

The plugin connects to the Voodle MCP server at `https://mcp.voodle.studio/mcp`
and adds skills that teach the model how to use it safely: quote the most a
video can cost, get your confirmation, create it, then follow it until the
video link is ready. Every Voodle plan, including Free, can connect.

## What is in this directory

One directory serves both ecosystems. Their manifests use different file
names, so they sit side by side without clashing:

| File                         | Read by                    | Purpose                                                               |
| ---------------------------- | -------------------------- | --------------------------------------------------------------------- |
| `.claude-plugin/plugin.json` | Claude Code                | Plugin identity and directory listing fields                          |
| `.mcp.json`                  | Claude Code                | The `voodle` HTTP MCP server, signed in with OAuth                    |
| `plugin.json`                | OpenAI (Agent Plugins 1.0) | Identity plus the `extensions["com.openai"]` listing and review cases |
| `mcp.json`                   | OpenAI (Agent Plugins 1.0) | The `voodle` streamable-HTTP server, OAuth with CIMD registration     |
| `skills/*/SKILL.md`          | Both                       | `voodle` (used automatically), `create-video`, `my-videos`, `credits` |
| `assets/icon.png`            | Both                       | 512 × 512 icon                                                        |

Claude Code reads only `.claude-plugin/plugin.json` and `.mcp.json`; OpenAI
reads only the root `plugin.json`, `mcp.json`, `skills/` and `assets/`. The
skills use only the portable frontmatter fields (`name`, `description`), so
both accept them unchanged.

`mcp.json` carries OpenAI's `extensions["com.openai"].auth` block (OAuth with a
Client ID Metadata Document). OpenAI requires it, but the strict Agent Plugins
1.0 MCP schema has no `extensions` key on a server entry, so a strict
validator reports that one key. It is kept on purpose.

## Claude Code

### Install the plugin (OAuth)

From the Voodle marketplace:

```bash
claude plugin marketplace add voodle-studio/voodle-plugins
claude plugin install voodle@voodle
```

Then run `/mcp` in Claude Code, select `plugin:voodle:voodle` and sign in. A
browser window opens the Voodle consent page; approve it and you are connected.

The skills are namespaced under the plugin:

- `/voodle:create-video [topic, script or link]`: a guided video, step by step;
- `/voodle:my-videos [words from a title]`: list and manage your projects;
- `/voodle:credits`: plan, balance, usage and credit history.

You don't need a command for everyday requests: ask for "a short whiteboard
video about the water cycle" and the `voodle` skill takes over.

### Try a local checkout

```bash
# Load the plugin for one session, straight from this directory:
claude --plugin-dir voodle-plugin

# Or install it through this repository as a local marketplace:
claude plugin marketplace add .
claude plugin install voodle@voodle
```

The plugin always points at production (`.mcp.json` carries a literal https
URL, which the plugin directory requires). To try a local or staging API, add
that server by hand instead of loading the plugin:

```bash
claude mcp add --transport http voodle-dev http://localhost:3000/mcp
```

### Add the server without the plugin

The plugin is the easiest route because it adds the skills, but the server can
also be added on its own, signing in with OAuth the same way:

```bash
claude mcp add --transport http voodle https://mcp.voodle.studio/mcp   # then /mcp to sign in
```

### Connect with an API key instead

For scripts, CI, or machines where a browser sign-in is awkward, create a key
at <https://voodle.studio/app/account#integrations> (choose only the scopes you
need; the key is shown once) and add the server by hand:

```bash
export VOODLE_API_KEY=vdl_live_...
claude mcp add --transport http voodle https://mcp.voodle.studio/mcp \
  --header "Authorization: Bearer $VOODLE_API_KEY"
```

Use either the plugin or this server, not both, or every Voodle tool appears
twice. The plugin's `.mcp.json` deliberately carries no `Authorization`
header: when a server rejects a configured header, Claude Code reports a
failed connection instead of falling back to OAuth, so a stale key would lock
plugin users out.

## claude.ai custom connector

Open this link while signed in to claude.ai to add Voodle as a custom
connector, with the name and URL filled in:

<https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Voodle&connectorUrl=https%3A%2F%2Fmcp.voodle.studio%2Fmcp>

Or add it by hand:

1. In claude.ai, open **Settings → Connectors** and choose **Add custom
   connector**.
2. Name it `Voodle` and enter `https://mcp.voodle.studio/mcp`. Leave the
   advanced OAuth client ID and secret empty; Claude registers itself.
3. Select **Connect**, sign in to Voodle if asked, review what Claude may do,
   and choose **Allow**.
4. In a conversation, enable Voodle from the tools menu.

**Connectors on claude.ai are OAuth only.** Each person signs in with their own
Voodle account, and you can disconnect at any time from
<https://voodle.studio/app/account#integrations>.

> **Never put a personal API key in an organization connector.** On Team and
> Enterprise plans, owners can add connectors for the whole organization. A key
> embedded there would let every member create videos and spend credits as
> you. Organization connectors must use OAuth so each member signs in as
> themselves.

In Claude, pass a document's text in the conversation; Claude cannot send
attached files to Voodle, but a public https link to a PDF, a Word or PowerPoint
file or a web page works.

## Claude Desktop

The simplest route is the custom connector above: connectors added on
claude.ai also appear in Claude Desktop.

To use an API key, run the remote server through
[`mcp-remote`](https://www.npmjs.com/package/mcp-remote). Add this to
`claude_desktop_config.json` (Settings → Developer → Edit Config) and restart
Claude Desktop:

```json
{
  "mcpServers": {
    "voodle": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.voodle.studio/mcp",
        "--header",
        "Authorization:${VOODLE_AUTH}"
      ],
      "env": {
        "VOODLE_AUTH": "Bearer vdl_live_..."
      }
    }
  }
}
```

The header value is passed through `env` with no space after the colon in
`args`; some launchers split arguments on spaces, which would break
`Authorization: Bearer …`. Node.js 18 or newer must be on the `PATH`.

## ChatGPT

Until Voodle is listed in the ChatGPT plugin directory, connect it as a custom
MCP server (the former "developer mode" flow). Your workspace's policies decide
whether custom servers are allowed.

1. Open <https://chatgpt.com/plugins>, select **+**, then **Add custom MCP
   server**.
2. Name it `Voodle`, add a short description, and under **Connection** enter
   `https://mcp.voodle.studio/mcp`.
3. Choose **OAuth** for authentication, read the risk warning and confirm, then
   select **Create as a plugin**.
4. Sign in to Voodle on the consent page and choose **Allow**.
5. Start a new conversation, type `@`, and pick Voodle.

In ChatGPT you can attach a PDF, a Word or a PowerPoint file and ask for a video
made from it. ChatGPT shows
only the informational plans and pricing page for credits and plans; buying
credits happens on voodle.studio.

## Codex

Add the Voodle marketplace and install the plugin, then sign in when Codex
asks (the marketplace entry authenticates on install):

```bash
codex plugin marketplace add voodle-studio/voodle-plugins
```

Then open the plugins list in Codex (or the ChatGPT desktop app), choose the
**Voodle** marketplace and install **voodle**. Codex reads the marketplace's
`.agents/plugins/marketplace.json` and this directory's `plugin.json` and
`mcp.json`. To try a local checkout, add the marketplace root instead:
`codex plugin marketplace add .` from a clone of this repository.

## Good to know

- **Credits.** Making a video spends credits. The model quotes the maximum with
  `estimate_cost`, asks you to confirm, and passes the confirmed amount as
  `max_credits`. Voodle charges for the scenes that get made, never more than
  that. Exports are free.
- **Video links are unlisted.** Anyone with the link can watch. Deleting the
  project removes the video and stops its link working.
- **Plan limits.** Videos carry a small "Made with voodle.studio" badge: always
  on the Free plan, and on paid plans until you switch it off (on voodle.studio,
  or by asking for an export without it). Each plan caps scenes per video, video
  length and export resolution; `get_generation_options` says which options
  your plan has and which plan opens the others.
- **Changing a video from chat:** on a whiteboard, photo or mixed video you can
  add a scene, rewrite one scene's narration or add a picture to a scene. Each
  costs a few credits, quoted first; ask for an export afterwards for a new link.
- **Not available from chat:** other edits (moving or deleting objects, the
  drawing hand, the music), any change to a cinematic or documentary video,
  buying credits and changing plans. Use voodle.studio.

## Troubleshooting

| Symptom                                                          | What to do                                                                                                                                                                         |
| ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/mcp` shows `plugin:voodle:voodle` as needing authentication     | Select it and sign in. Tokens refresh on their own; you only sign in again after disconnecting, a password change or reset, "sign out other sessions", or 60 days without use.     |
| Connection fails with 401 after it worked before                 | The connection or key was revoked (from Account → Connected apps, a password change or reset, or "sign out other sessions"). Reconnect, or create a new key.                       |
| Connection fails with 503                                        | Voodle connections are temporarily switched off. Try again later; nothing was charged.                                                                                             |
| "Voodle connections are in private beta."                        | Your account is not in the beta yet. Contact <info@voodle.studio>.                                                                                                                 |
| A tool error says the key doesn't have a scope                   | API keys carry only the scopes chosen at creation. Create a new key with the scope named in the error. OAuth connections ask you to reconnect and allow it instead.                |
| "Rate limited, retry in Ns." or "Too many requests"              | You hit the per-minute request limit. Wait the stated time; checking a video's status no more than every 5 seconds avoids it.                                                      |
| Tools appear twice in Claude Code                                | Both the plugin and a manually added Voodle server are configured. Remove one (`claude mcp remove voodle`).                                                                        |
| A create call timed out or failed without a clear answer         | Don't create again. Ask for your recent projects (`list_projects`) or the job status: the video may already be in progress, and a second request would be charged again.          |
| The video failed at the render step                              | The scenes are saved. Shorten the video in the editor if it is longer than your plan allows, then ask for an export (`export_video`); exports are free.           |
| Claude Desktop cannot start `mcp-remote`                         | Install Node.js 18+, then check `~/Library/Logs/Claude/mcp*.log` (macOS) or `%APPDATA%\Claude\logs` (Windows).                                                                     |

Support: <info@voodle.studio> · Setup guide: <https://voodle.studio/integrations/>
· Privacy: <https://voodle.studio/privacy/> · Terms: <https://voodle.studio/terms/>
