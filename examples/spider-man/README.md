# Spider-Man

> Make a Spider-Man Minecraft skin.

![The finished skin, from left to right: front, right, back, left](preview.png)

Ask your connected assistant to make the skin with the prompt above for its own interpretation. To reproduce the pictured character, use the saved paint operations below. The preview and the playable texture were generated from that exact batch in a local PixelSkin MCP session.

**[Download the finished 64×64 skin](https://raw.githubusercontent.com/AxisLabAI/pixelskin-mcp/main/examples/spider-man/skin.png)** and choose **Classic** arms when importing it into Minecraft. The wide image above is the inspection preview; the square PNG is the file to import.

## Reproduce the example

1. Call `create_skin` with a fresh UUID as `requestId`, `title: "Spider-Man"` and `skinType: "classic"`. Keep the returned `sessionId` and `revisionId`.
2. Call `apply_skin_ops` with a new `requestId`, the same `sessionId`, the initial `revisionId` as `parentRevisionId`, and the entire array from [ops.json](ops.json) as `ops`. The batch contains 50 operations. The character is painted face by face, then the finished arm and leg are mirrored.
3. Call `get_skin` with the session ID. Look for the tilted white eye lenses, webbed mask and dark spider on the chest. The tool also returns an editor link if you want to change the design by hand.
4. To export your own copy from the hosted service, request `export_skin` with the same session ID and `includeBase64: true`. Follow the sign-in or unlock prompt if one appears. After a successful export, decode `structuredContent.pngBase64` as a PNG.

For a second revision, try: **“Make the blue sections of the suit navy.”**

[Browse all skins](../../README.md#example-skins) · [Connect your assistant](../../README.md#connect-claude-chatgpt-cursor-or-codex) · [MCP documentation](https://pixelskin.app/mcp)
