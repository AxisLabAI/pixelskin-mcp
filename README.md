# PixelSkin MCP — Minecraft Skin MCP Server

[![PixelSkin MCP — Minecraft skins made in chat. Iron Man rendered from the included skin.](assets/banner.png)](https://pixelskin.app/mcp)

[Quick start](#connect-claude-chatgpt-cursor-or-codex) · [Skin gallery](#example-skins) · [Install the painting skill](#install-the-painting-skill) · [MCP documentation](https://pixelskin.app/mcp) · [Web editor](https://pixelskin.app/editor)

Describe a Minecraft character in your AI chat. PixelSkin paints it on a 64×64 canvas, saves each revision, and lets you open the same skin in the [3D editor](https://pixelskin.app/editor) to finish it by hand.

## Example skins

| [Iron Man](examples/iron-man/README.md) | [Venom](examples/venom/README.md) | [Spider-Man](examples/spider-man/README.md) |
| :---: | :---: | :---: |
| [![Iron Man with a gold faceplate and cyan chest reactor](assets/iron-man.png)](examples/iron-man/README.md) | [![Venom with a white spider emblem and pink tongue](assets/venom.png)](examples/venom/README.md) | [![Spider-Man with white eye lenses and a red and blue webbed suit](assets/spider-man.png)](examples/spider-man/README.md) |
| [Download PNG](https://raw.githubusercontent.com/AxisLabAI/pixelskin-mcp/main/examples/iron-man/skin.png) | [Download PNG](https://raw.githubusercontent.com/AxisLabAI/pixelskin-mcp/main/examples/venom/skin.png) | [Download PNG](https://raw.githubusercontent.com/AxisLabAI/pixelskin-mcp/main/examples/spider-man/skin.png) |

Select a character to see its prompt, four-view preview and exact paint operations. Each download is a playable Classic skin. [How to use a skin in Minecraft](https://pixelskin.app/blog/how-to-change-minecraft-skin)

## Connect Claude, ChatGPT, Cursor, or Codex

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

## Install the painting skill

The [painting skill](skills/pixelskin/SKILL.md) teaches your agent how to shade a Minecraft skin, mirror details across limbs, and check the result from four angles. [Connect the PixelSkin MCP server](#connect-claude-chatgpt-cursor-or-codex), then run this command in your project and choose your agent:

```sh
npx skills add AxisLabAI/pixelskin-mcp --skill pixelskin
```

Try it: **“Make an Iron Man Minecraft skin.”**

For a manual Claude Code install, copy `skills/pixelskin` into `.claude/skills/` and invoke `/pixelskin` with your character description. In a client without skill installation, share the skill file as context.

## Preview and export

Painting and previewing through MCP use your assistant's model. Your AI client's usage limits may apply. Sign in to PixelSkin to export your own finished skin. Your first three skin unlocks are free. Each additional skin costs five PixelSkin credits to unlock, with your confirmation. You can export an unlocked skin again for free.

## More from PixelSkin

<a href="https://pixelskin.app/"><img src="assets/pixelskin-icon.png" width="48" height="48" alt="PixelSkin home"></a>

- [Generate skins from code](https://pixelskin.app/api-docs) with the PixelSkin API.
- [Read the changelog](https://pixelskin.app/changelog) for new tools and editor features.
- [Report a setup issue](https://github.com/AxisLabAI/pixelskin-mcp/issues) with the name of your client and the step where you got stuck.

## License

The configurations, skill, documentation, and original contributions to the examples are available under the [MIT License](LICENSE). The three skins are unofficial fan interpretations of Marvel characters. Rights to those characters and their names belong to their respective owners. The painting engine runs on the hosted PixelSkin service.
