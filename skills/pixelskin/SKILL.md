---
name: pixelskin
description: Paint Minecraft skins with the PixelSkin MCP server (https://pixelskin.app/mcp). Use when the user wants to create, edit, review, or export a Minecraft Java/Bedrock skin, or turn a character description or reference image into a 64x64 skin.
license: MIT
metadata:
  author: AxisLabAI
  runtime: [claude-code, codex, cursor]
permissions:
  filesystem: none
  network: https://pixelskin.app/mcp
  shell_exec: false
---

# PixelSkin skin painting

PixelSkin runs the painting engine in the cloud. You do the design work and send small, exact surface operations. PixelSkin applies them, saves a revision, and returns a shaded 4-view preview so you can check your work.

## Tools

| Tool                | Use it to                                                                                      |
| ------------------- | ---------------------------------------------------------------------------------------------- |
| `create_skin`       | Start a session (`classic` = 4px arms, `slim` = 3px arms), or copy one with `sourceSessionId`. |
| `apply_skin_ops`    | Paint. Up to 120 ops per call, applied in order as one revision.                               |
| `get_skin`          | Look at the latest revision (or an older `revisionId`) and the revision list.                  |
| `switch_skin_model` | Convert between classic and slim. Switching back right away restores the pixels exactly.       |
| `list_skins`        | Find sessions you created earlier.                                                             |
| `export_skin`       | Get the final 64x64 PNG as a file (`includeBase64: true`) plus the editor link.                |

Every write (`create_skin`, `apply_skin_ops`, `switch_skin_model`) needs a new UUID in `requestId`. If a call times out, retry with the same `requestId`. The server returns the saved result and does not paint twice.

## Workflow

1. **Plan before painting.** List the materials (skin, hair, eyes, top, trousers, shoes, accessories) and give each 2 to 4 shades. Note which details come from the reference, which you infer by symmetry, and which you invent (the back is usually invented).
2. **Create** the session with the right arm model as soon as you know the character, before you write any ops. In hosts with MCP Apps this opens the live 3D canvas right away, and it updates by itself after every later write. Slim fits most slender or female characters. Classic is the default.
3. **Block in** every base face in one short `apply_skin_ops` call, so the user sees color quickly. Use `fill_surface` on all six faces of every part, including top and bottom. Use `mirror_part` to copy a finished arm or leg to the other side.
4. **Detail** with `fill_rect` and `apply_pattern`: face, hairline, clothing seams, belt, shoes. Then add the overlay (hair volume, hat, hood, jacket edges, sleeves, cuffs).
5. **Inspect** the returned image. Its four views, left to right, are the front, the character's right side, the back, and the character's left side. Check the colors, the face, the left/right placement, and that the front and back line up at the side seams.
6. **Refine** for 1 or 2 rounds, fixing only clear problems. Pass `parentRevisionId` if the user may also be editing in the canvas.
7. **Finish** by giving the user one markdown link, `[Edit in PixelSkin](<editorUrl>)`, from the latest result. The editor opens the skin in 3D for hand edits and downloads the PNG. Do not add separate download links. The link lasts 7 days. Call `export_skin` with `includeBase64: true` only when the user asks for the file in chat.

## Verification Checklist

- [ ] Before painting, confirm that the client lists `create_skin` and `apply_skin_ops` from PixelSkin.
- [ ] Inspect the latest four-view preview for unpainted faces and gaps where the front and back meet. Correct any gaps and inspect the new revision.
- [ ] Share the editor link from the revision you inspected.

## Coordinates

Surface ids are `part/face/layer`:

- parts: `head`, `body`, `right_arm`, `left_arm`, `right_leg`, `left_leg`
- faces: `front`, `back`, `right`, `left`, `top`, `bottom`
- layers: `base` (the body, always opaque) and `overlay` (worn layer, transparent where unused)

Local pixel `(u, v)`: `(0, 0)` is the top-left of the face seen from outside. `u` grows to the right and `v` grows downward. You never use raw 64x64 UV offsets.

| Part           | front/back (w x h) | right/left | top/bottom |
| -------------- | ------------------ | ---------- | ---------- |
| head           | 8x8                | 8x8        | 8x8        |
| body           | 8x12               | 4x12       | 8x4        |
| arms (classic) | 4x12               | 4x12       | 4x4        |
| arms (slim)    | 3x12               | 4x12       | 3x4        |
| legs           | 4x12               | 4x12       | 4x4        |

How each face is oriented:

- `front`: faces the viewer. `u=0` is the character's right side.
- `back`: seen from behind. `u=0` is the character's left side.
- `right`: the character's right flank. Seen from that side, `u=0` is the back edge.
- `left`: the character's left flank. Seen from that side, `u=0` is the front edge.
- `top`: seen from above with the front at the bottom of the view (`v=max` touches the front).
- `bottom`: seen from below with the front at the top of the view (`v=0` touches the front).

**Left and right always mean the character's own sides.** In the front view, `right_arm` appears on the image's left. In the back view, `left_arm` appears on the image's left.

## Operations

- `fill_surface {surface, color}`: paint a whole face.
- `fill_rect {surface, u, v, width, height, color}`: paint a rectangle inside one face.
- `apply_pattern {surface, u, v, palette, rows}`: pixel art anchored at `(u, v)`. `palette` maps single characters to colors, for example `{"h": "#3b2a1f", "e": "#ffffff"}`. `rows` are strings, one character per pixel. `.` keeps the existing pixel. Each row must fit within the face width.
- `paint_pixels {surface, pixels: [{u, v, color}]}`: a few single pixels.
- `mirror_part {from, layer}`: copy a whole arm or leg onto the opposite one, mirrored. `layer` is `base`, `overlay`, or `both`.
- `mirror_surface {from}`: copy one right/left face onto its mirror counterpart.
- `clear_surface {surface}`: make an overlay face fully transparent.

Colors are `#RRGGBB`, `#RRGGBBAA`, or `transparent` (overlay only). Base colors must be opaque.

## Pixel-art rules

- Faces are tiny. Use bold, simple shapes and 2 to 4 shades per material. Prefer patterns over long pixel lists.
- Head front (8x8): hair usually covers rows `v=0..1`, or more for a fringe. Eyes sit on rows `v=4..5`, typically 2px wide with a white and a pupil pixel. The mouth goes around `v=6`. Keep one pixel of skin between the eyes and the sides when possible.
- Paint the head's back, sides, and top so the hair wraps around consistently.
- Add a slightly darker shade at the bottom of the sleeves and trouser legs, and give shoes their own color on the bottom rows of the legs and on the leg `bottom` faces.
- Use the overlay only for things that stand out from the body: hair volume, hats, hoods, jacket edges, sleeves, and cuffs. Leave unused overlay faces transparent. Do not paint the whole overlay with copies of the base.
- Keep the front and back consistent where they meet the side faces, so seams line up on the 3D model.

## Example batch

```json
{
  "requestId": "6f1c0a8e-2b6e-4c6a-9d43-2a1f7a0c9e11",
  "sessionId": "<sessionId>",
  "ops": [
    { "op": "fill_surface", "surface": "head/front/base", "color": "#c68c5a" },
    {
      "op": "fill_rect",
      "surface": "head/front/base",
      "u": 0,
      "v": 0,
      "width": 8,
      "height": 2,
      "color": "#3b2a1f"
    },
    {
      "op": "apply_pattern",
      "surface": "head/front/base",
      "u": 1,
      "v": 4,
      "palette": { "w": "#ffffff", "b": "#2d5fa8" },
      "rows": ["wb..bw"]
    },
    { "op": "fill_surface", "surface": "body/front/base", "color": "#2e7d32" },
    {
      "op": "fill_surface",
      "surface": "right_arm/front/base",
      "color": "#2e7d32"
    },
    { "op": "mirror_part", "from": "right_arm", "layer": "base" }
  ]
}
```

## Connecting

The server URL is `https://pixelskin.app/mcp` (Streamable HTTP).

- **Claude (web/desktop):** Settings, Connectors, Add custom connector, then paste the URL.
- **Claude Code:** `claude mcp add --transport http pixelskin https://pixelskin.app/mcp`
- **Codex:** in `~/.codex/config.toml`, add

  ```toml
  [mcp_servers.pixelskin]
  url = "https://pixelskin.app/mcp"
  ```

- **Cursor / Antigravity:** `{"mcpServers": {"pixelskin": {"url": "https://pixelskin.app/mcp"}}}`
- **MCP Inspector:** `npx @modelcontextprotocol/inspector --transport http --server-url https://pixelskin.app/mcp`

Hosts that support MCP Apps also show a live 3D canvas: the character walks in place, the user can orbit it freely, toggle Classic/Slim, download the PNG, or open it in the editor. `create_skin` and `get_skin` open it; later edits update the open canvas.
