# PixelSkin MCP

Make and edit Minecraft skins in your AI chat. Connect your assistant to PixelSkin, describe a character, then ask for changes while looking at the same skin. This repository contains the official client configurations, painting skill, and three worked examples for the hosted PixelSkin MCP server.

![Iron Man Minecraft skin with red and gold armor and a cyan arc reactor](examples/iron-man/preview.png)

## Example skins

| Iron Man | Venom | Spider-Man |
| --- | --- | --- |
| [Reproduce the armor](examples/iron-man/README.md) | [Reproduce the symbiote](examples/venom/README.md) | [Reproduce the webbed suit](examples/spider-man/README.md) |
| [Download skin](examples/iron-man/skin.png) | [Download skin](examples/venom/skin.png) | [Download skin](examples/spider-man/skin.png) |

Each example includes a prompt, the exact paint operations, a four-view preview, and a Classic 64×64 skin.

## Connect your assistant

**Server URL:** `https://pixelskin.app/mcp` (Streamable HTTP)

Paste this into an assistant that supports remote MCP:

> Help me set up the PixelSkin MCP server (https://pixelskin.app/mcp), then use it to make an Iron Man Minecraft skin.

If your assistant asks you to add the server yourself, use the configuration for your client:

| Client | Setup |
| --- | --- |
| Claude Code | Open this folder in Claude Code and approve the project server from [`.mcp.json`](.mcp.json). In another project, run `claude mcp add --transport http pixelskin https://pixelskin.app/mcp`. Use `/mcp` to check the connection. |
| Cursor | Open this folder in Cursor and enable PixelSkin in MCP settings. For another workspace, merge the `pixelskin` entry from [`.cursor/mcp.json`](.cursor/mcp.json) into its project MCP configuration. |
| Codex | Add the table from [`.codex/config.toml`](.codex/config.toml) to your Codex configuration. To register the endpoint from the CLI, run `codex mcp add pixelskin --url https://pixelskin.app/mcp`. |
| ChatGPT or Claude | Add the server URL as a remote app or custom connector. See the [client setup guide](https://pixelskin.app/mcp#connect). |

Once connected, try **“Make an Iron Man Minecraft skin.”** Your assistant can start a Classic or Slim skin, paint it, inspect a revision, and open the result in the web editor. Clients that support MCP Apps can also display an interactive canvas.

## Give your agent the painting skill

The [PixelSkin skill](skills/pixelskin/SKILL.md) explains how to paint individual faces, mirror limbs and check a revision. In a Claude Code project, copy the `skills/pixelskin` directory into `.claude/skills/`, then invoke `/pixelskin` with a character description. In other clients, give the assistant the skill file as context alongside your prompt. The skill uses the same MCP connection configured above.

## Preview and export

Painting and previewing through MCP use your assistant's model. Your AI client's usage limits may apply. Sign in to PixelSkin to export your own finished skin. Your first three skin unlocks are free. Each additional skin costs five PixelSkin credits to unlock, with your confirmation. You can export an unlocked skin again for free.

## License

The configurations, skill, documentation, and original contributions to the examples are available under the [MIT License](LICENSE). The three skins are unofficial fan interpretations of Marvel characters. Rights to those characters and their names belong to their respective owners. The painting engine runs on the hosted PixelSkin service.
