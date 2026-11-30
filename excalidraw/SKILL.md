---
name: excalidraw
description: Draw, edit, and export Excalidraw diagrams on a live canvas with the mcp-excalidraw-server CLI. Use when asked to draw, sketch, or visualize a diagram, convert Mermaid to Excalidraw, export .excalidraw/PNG/SVG files, render a saved .excalidraw file to an image, or check, start, or stop the Excalidraw canvas.
---

# Excalidraw

Drive a live Excalidraw canvas with the upstream CLI (tested with 2.2.0), installed and pinned through mise:

```sh
mcp-excalidraw-server <command>
```

If it isn't on PATH, use `npx -y mcp-excalidraw-server@2.2.0` instead.

Commands below omit that prefix. Results are JSON on stdout, except `describe` (plain text) and, without `--out`, `export` (scene JSON) and SVG `screenshot`/`render` (raw SVG). Exit code 3 means the canvas is unreachable; 4 means the command needs a browser tab.

## Canvas

- **Check:** `status`. `"running": true` means the backend is up; `browserClients` counts open browser tabs. It exits 3 when no canvas is running, which is a normal answer, not an error. Use the URL the CLI reports; respect an existing `EXPRESS_SERVER_URL` or `--url`.
- **Herdr panel canvas:** a canvas from Herdr's Excalidraw panel runs on a port in 7700–7799 that the user names or pastes as a URL. Address it with `EXCALIDRAW_NO_AUTOSTART=1 mcp-excalidraw-server --url http://127.0.0.1:<port> …`; exit 3 means it was stopped, so tell the user instead of starting a canvas.
- **Start:** `start`. Canvas commands also autostart the backend.
- **Stop:** `stop`, only when the user asks. Unless `EXCALIDRAW_DATA_DIR` is set, the scene and snapshots live in memory, so export first.

If startup fails, read stderr. For a port conflict, identify the other service (`ss -ltnp 'sport = :3000'`, `docker ps --filter publish=3000`) and tell the user. Do not stop it or switch ports yourself.

`screenshot` renders on the canvas server, so you can check your own work without a browser. Only `mermaid` needs a connected tab: load the `agent-browser` skill and open the canvas URL in a named session, or ask the user to open it. Keep the tab open until the conversion is done and checked. Still give the user the canvas URL so they can watch.

## Workflow

1. Clarify ambiguous requests. Run `describe` before changing an existing canvas, and never clear someone else's diagram.
2. Plan coordinates: x grows right, y grows down, (0, 0) is the scene origin. Use the [design guide](references/cheatsheet.md#design-guide) for sizes and colors.
3. Create shapes, then arrows, in one `add` call. Give elements readable `id`s:

   ```sh
   mcp-excalidraw-server add <<'EOF'
   [
     {"id": "api", "type": "rectangle", "x": 0, "y": 0, "width": 160, "height": 60, "text": "API"},
     {"id": "db", "type": "rectangle", "x": 0, "y": 160, "width": 160, "height": 60, "text": "Postgres"},
     {"type": "arrow", "x": 0, "y": 0, "startElementId": "api", "endElementId": "db"}
   ]
   EOF
   ```

4. `screenshot --out <file>.png`, look at the image, and fix [quality issues](#quality-check) before adding more. Add `--scale 2` for dense diagrams, or `--ids a,b` / `--frame <id>` to render one part.
5. Tidy with `arrange align|distribute`, then screenshot the final state again.
6. Save with `export --out <name>.excalidraw`. For important deliverables, check the saved file too, since export and the canvas can differ: `render <name>.excalidraw --out <name>-check.png` draws a file without the canvas. For an image deliverable, use `screenshot --out <name>.png` (add `--embed-scene`, PNG only, for an editable `.excalidraw.png` that can be re-imported or rendered later) or `.svg`. Use `share` only when the user wants an external link; anyone with the full link can view the upload.

## Element rules

- Label shapes with `"text"`. Bind arrows with `startElementId` / `endElementId`; bound arrows follow shapes moved via the CLI.
- Keep labels on one line: start with width ≥ `labelChars * 12`, then check the render.
- Don't put `text` on large background zones; it is centered over the children. Add a separate `text` element at the zone's top-left.
- Bound arrows are straight edge-to-edge lines that ignore custom waypoints and obstacles, even with `elbowed: true`. For a custom route, omit the bindings and supply `points` (relative to the arrow's `x`/`y`): 3+ points with `"roundness": {"type": 2}` for curves, or right-angle segments with `"elbowed": true`. Move unbound arrows yourself when shapes move.
- Use arrow labels only when essential, 12 characters or fewer.

## Editing

Get IDs and positions from `describe` (or `selection` for elements currently selected in the browser tab), then use `update <id> --set '{...}'`, `delete <id>`, or several changes in one `apply`. `apply` is not atomic: earlier changes stay if a later one fails, so inspect the scene before retrying.

Run `snapshot save <name>` before risky edits; `snapshot restore <name>` replaces the whole scene. `import --replace` and `clear --yes` wipe the scene, so snapshot or export first.

`arrange duplicate` copies keep their arrows pointing at the original shapes. Add new arrows between the copies.

**Imported or browser-synced scenes** use native Excalidraw elements. CLI-created elements switch to this format on the first sync from an open tab: a click or keypress in the tab followed by a change, the "Sync to Backend" button, or any `mermaid` run, which converts the whole scene:

- Labels are separate text elements. Update the one found by `query --type text --filter containerId=<shape-id>`. Setting `text` on the shape changes the rendered label but not the stored text element, so `export` keeps the old text.
- Arrows don't follow CLI moves until you [rebind them](references/cheatsheet.md#editing-imported-or-browser-synced-diagrams).
- Duplicating a shape doesn't copy its label. Rebuild labeled copies with `add` instead.

## Mermaid

`mermaid diagram.mmd` (or `mermaid -` for stdin) works well for flowcharts and sequence diagrams. Use `add` when layout precision matters.

- Output is added to the existing scene, usually at the origin. Snapshot first, and don't run the conversion twice.
- Exit 0 only means the request was sent. Confirm new elements with `describe`, then screenshot.
- ER diagrams become a single image. Headless `screenshot` and `render` draw it without its text, so check it with `screenshot --renderer browser` while the tab is open. `share` drops the image. Build editable ER diagrams with `add`.

## Quality check

After each batch, fix these in the screenshot before continuing:

- Truncated text (shape too small).
- Overlapping shapes, or zones without padding around their children.
- Arrows or arrow labels crossing unrelated shapes.
- Fonts under 16 for body text or 20 for titles.

If elements seem missing, they may be off-screen: zoom to fit (Shift+1) or ask the user to.

## Reference

- [references/cheatsheet.md](references/cheatsheet.md): all commands, the element format, imported-diagram repairs, export limits, and the design guide.
- Upstream: https://github.com/yctimlin/mcp_excalidraw
