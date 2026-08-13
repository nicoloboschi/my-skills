---
name: whiteboard
description: Draw diagrams on a local Excalidraw whiteboard in Chrome. Use whenever the user says "show me on the whiteboard", "draw this", "sketch this out", "put it on the whiteboard", or asks to visualize/diagram an architecture, flow, or design — and when they want an existing whiteboard drawing changed, extended, or cleared.
---

# Whiteboard (local Excalidraw)

Draw on a real Excalidraw canvas running locally by pushing elements through the
app's own API — not by dragging the mouse.

The whiteboard lives at a **fixed URL: `http://localhost:3999`**. It runs from a
clone of excalidraw at `~/dev/excalidraw`, as a **dev** build — that is what
exposes the `window.h` debug handle this skill depends on. Override with
`WHITEBOARD_PORT` / `EXCALIDRAW_REPO`.

## Always append

**Every drawing is added to the board. You never replace or erase what is already
on it.** The canvas is a board the user is watching and may have drawn on
themselves; wiping it loses work that cannot be recovered.

- `wb.draw()` appends, always. There is no replace mode — `{ append: false }`
  throws.
- New batches are placed **below** the existing content automatically
  (`place: "below"`, the default), so author coordinates from wherever is
  convenient and they land in free space.
- `wb.clear()` and `wb.remove()` are the only ways to take something off the
  board, and you call them **only when the user explicitly asks** ("clear the
  whiteboard", "remove the cache box", "redraw that diagram"). A new drawing
  request is never an instruction to erase the old one.

## 1. Make sure the dev server is up

```bash
curl -fsS --max-time 2 http://localhost:3999/ 2>/dev/null | grep -q '@vite/client' && echo up || echo down
```

`up` — go to step 2. `down` — start it (in the background) and wait for it:

```bash
cd ~/dev/excalidraw && VITE_APP_PORT=3999 nohup yarn start --strictPort --no-open >/tmp/excalidraw-3999.log 2>&1 &
```

```bash
for i in $(seq 1 45); do
  curl -fsS --max-time 2 http://localhost:3999/ 2>/dev/null | grep -q '@vite/client' && { echo up; break; }
  sleep 2
done; tail -5 /tmp/excalidraw-3999.log
```

Takes 5–15s. `--strictPort` keeps the URL predictable instead of letting vite
drift to another port; `--no-open` stops it popping its own tab. If it never comes
up, read the log and relay what it says — do not start a second server elsewhere.

## 2. Get a tab on the whiteboard

Call `tabs_context_mcp` first; reuse a tab already on `http://localhost:3999`,
otherwise `tabs_create_mcp` + `navigate`. Keep the tab id and **do not close it** —
the user is looking at it. If a later call says the tab is gone, re-run
`tabs_context_mcp` and redo steps 2–3; the canvas is restored from localStorage,
so nothing is lost.

## 3. Bootstrap the page

Run this with `javascript_tool` **before every drawing session** — page state dies
on reload, so never assume it stuck. Replace `REPO` if `EXCALIDRAW_REPO` is set.
It defines `window.wb`.

```js
const REPO = "/Users/you/dev/excalidraw"; // absolute path to the clone
const { convertToExcalidrawElements, CaptureUpdateAction } =
  await import(`/@fs${REPO}/packages/excalidraw/index.tsx`);
if (!window.h?.app) throw new Error("window.h missing — this tab is not the Excalidraw DEV server");

const live = () => window.h.elements.filter((e) => !e.isDeleted);

// The app saves to localStorage from its onChange handler, which bails while
// document.hidden — and an automated tab usually is. Flush explicitly, or the
// drawing is gone on the next reload.
const persist = async () => {
  const els = live();
  try {
    const { LocalData } = await import(`/@fs${REPO}/excalidraw-app/data/LocalData.ts`);
    LocalData._save(els, window.h.state, {}, () => {});
    LocalData.flushSave();
    if (JSON.parse(localStorage.getItem("excalidraw") || "[]").length === els.length) return "app";
  } catch {}
  localStorage.setItem("excalidraw", JSON.stringify(els));
  return "direct";
};

const commit = async (elements) => {
  window.h.app.updateScene({ elements, captureUpdate: CaptureUpdateAction?.IMMEDIATELY });
  return persist();
};

// No scroll-to-fit on the debug handle, so use the Shift+1 shortcut.
const zoomFit = () => {
  const c = document.querySelector(".excalidraw canvas.interactive") || document.querySelector(".excalidraw");
  c.dispatchEvent(new KeyboardEvent("keydown", { key: "1", code: "Digit1", shiftKey: true, bubbles: true }));
  return window.h.state.zoom.value;
};

const bounds = () => {
  const els = live();
  if (!els.length) return null;
  const b = els.reduce((a, e) => ({
    minX: Math.min(a.minX, e.x), minY: Math.min(a.minY, e.y),
    maxX: Math.max(a.maxX, e.x + (e.width || 0)), maxY: Math.max(a.maxY, e.y + (e.height || 0)),
  }), { minX: Infinity, minY: Infinity, maxX: -Infinity, maxY: -Infinity });
  return { minX: Math.round(b.minX), minY: Math.round(b.minY),
           maxX: Math.round(b.maxX), maxY: Math.round(b.maxY),
           width: Math.round(b.maxX - b.minX), height: Math.round(b.maxY - b.minY) };
};

// draw(skeletons, { place = "below" | "right" | null, fit = true })
// ALWAYS appends: `place` decides where the batch lands, erasing is a separate call.
const draw = async (skeletons, opts = {}) => {
  const { place = "below", fit = true } = opts;
  if (opts.append === false) {
    throw new Error("draw() always appends — use wb.remove([ids]) or wb.clear() explicitly instead");
  }
  // Arrow start/end ids resolve only against the SAME call — anything else is a
  // silently unbound arrow, so refuse it rather than drawing something wrong.
  const batch = new Set(skeletons.map((s) => s.id).filter(Boolean));
  const bad = skeletons.filter((s) => s.type === "arrow").flatMap((s) =>
    ["start", "end"].filter((k) => s[k]?.id && !s[k].type && !batch.has(s[k].id))
      .map((k) => `${s.id ?? "arrow"}.${k} -> ${s[k].id}`));
  if (bad.length) throw new Error(`arrow targets not in this draw() call: ${bad.join(", ")}`);

  // Absolute coordinates + no auto-layout: without this, a second diagram lands
  // on top of the first.
  const b = place ? bounds() : null;
  const xs = skeletons.map((s) => s.x).filter((n) => typeof n === "number");
  const ys = skeletons.map((s) => s.y).filter((n) => typeof n === "number");
  const GAP = 120;
  const dx = b && place === "right" && xs.length ? Math.max(0, b.maxX + GAP - Math.min(...xs)) : 0;
  const dy = b && place === "below" && ys.length ? Math.max(0, b.maxY + GAP - Math.min(...ys)) : 0;
  const moved = dx || dy
    ? skeletons.map((s) => ({ ...s, x: typeof s.x === "number" ? s.x + dx : s.x,
                                    y: typeof s.y === "number" ? s.y + dy : s.y }))
    : skeletons;

  // regenerateIds:false keeps the ids you author, so wb.remove(id) works later.
  const els = convertToExcalidrawElements(moved, { regenerateIds: false });
  await commit([...live(), ...els]);
  if (fit) zoomFit();
  return { added: els.length, total: live().length, offset: { dx, dy } };
};

window.wb = {
  draw, bounds, zoomFit, persist,
  list: () => live().map((e) => ({ id: e.id, type: e.type, x: Math.round(e.x), y: Math.round(e.y),
    w: Math.round(e.width), h: Math.round(e.height), text: e.text ?? undefined,
    containerId: e.containerId ?? undefined })),
  // Destructive — never implied by a draw request, only by an explicit ask.
  remove: async (ids) => { const drop = new Set([].concat(ids));
    await commit(live().filter((e) => !drop.has(e.id) && !drop.has(e.containerId)));
    return live().length; },
  clear: async () => { await commit([]); return "cleared"; },
};
`ready (${wb.list().length} elements)`
```

## 4. Draw

One `draw()` call for the whole diagram, appended below whatever is already there:

```js
await wb.draw([
  { type: "rectangle", id: "client", x: 100, y: 100, width: 180, height: 90,
    backgroundColor: "#a5d8ff", strokeColor: "#1971c2", fillStyle: "solid",
    roundness: { type: 3 }, label: { text: "Client", fontSize: 18 } },
  { type: "rectangle", id: "api", x: 460, y: 100, width: 180, height: 90,
    backgroundColor: "#b2f2bb", strokeColor: "#2f9e44", fillStyle: "solid",
    roundness: { type: 3 }, label: { text: "API", fontSize: 18 } },
  { type: "arrow", id: "client-api", x: 290, y: 145, width: 160, height: 0,
    start: { id: "client" }, end: { id: "api" }, label: { text: "HTTP", fontSize: 14 } },
])
```

It returns `{ added, total, offset }` — `offset` is how far the batch was pushed
to clear the existing content. `draw` is async: `await` it.

Read `reference.md` next to this file for the element format, styling, arrows,
frames and a palette before composing anything beyond labelled boxes.

## 5. Screenshot the tab and show the user

Always — it is how you catch overlapping shapes or arrows that missed their
anchors, and they asked to be *shown* something.

## API on the page

| call | does |
|---|---|
| `wb.draw(skeletons, { place = "below", fit = true })` | append elements. `place`: `"below"` \| `"right"` \| `null` (literal coordinates). Returns `{added, total, offset}` |
| `wb.list()` | current elements as `{id, type, x, y, w, h, text}` — use before editing |
| `wb.bounds()` | bounding box of the board, or `null` if empty |
| `wb.remove(ids)` | delete by id — **only on an explicit request** |
| `wb.clear()` | empty the canvas — **only on an explicit request** |
| `wb.zoomFit()` | zoom to fit (Shift+1) |
| `wb.persist()` | force-save to localStorage (`draw` already does this) |

**Draw each diagram in a single `draw()` call.** Arrow `start`/`end` ids resolve
only against shapes listed in that same call; pointing at a box already on the
canvas leaves the arrow silently unbound, so `draw()` throws if you try.

**Give every element an id, arrows included.** Removing a container drops its own
bound label, but an unnamed arrow (and its label) can only be found by coordinate
afterwards — as can a shape created inline by an arrow endpoint
(`end: { type: "rectangle" }`), which gets a generated id. Declare endpoints as
real elements instead. Ids also need to be unique across the whole board: a second
diagram reusing `api` logs `Duplicate id found` and drops that element, so prefix
them per diagram (`auth-api`, `ingest-api`).

## Judgement

- **A new request means a new drawing on the board**, placed below the last one.
  Do not clear first, and do not ask whether to clear — just draw.
- **Extending an existing diagram**: `wb.list()` first to see the real ids and
  coordinates, then `draw(..., { place: null })` so your coordinates are taken
  literally and the additions land inside that diagram. New arrows still cannot
  bind to shapes from an earlier call — to rewire a diagram, `wb.remove()` its ids
  and redraw the whole thing in one call.
- **Redrawing after a mistake** (overlaps, wrong layout): `wb.remove()` the ids
  you just added — yours, not the user's — then draw again.
- `wb.clear()` only when the user asks for a blank board, in those words.
- Use `wb.bounds()` to see where your batch will land, or to title a diagram above
  itself with `place: null`.
- Lay out on a grid, ~60–80px between boxes. There is no auto-layout, so sloppy
  coordinates give overlapping arrows.
- Drawings persist in localStorage across restarts, so the canvas may already hold
  the user's own work from a previous session. Appending keeps it safe.

## When it breaks

- **Port 3999 already taken by something else** (`lsof -nP -iTCP:3999 -sTCP:LISTEN`)
  — free it, or re-run step 1 with `VITE_APP_PORT=4001` and use that URL
  throughout. Do not let vite pick its own port.
- **`window.h missing`** — the tab is not on the dev server (a real excalidraw.com
  tab, or a stale URL). Re-check step 1 and navigate to `http://localhost:3999`.
- **`Failed to fetch dynamically imported module`** — either the dev server died
  (re-run step 1, re-navigate, re-bootstrap) or `REPO` is wrong. The import path
  must be `/@fs` + the **absolute** path of the clone; a bare
  `/packages/excalidraw/index.tsx` does not resolve.
- **Drawing vanishes after reload** — `wb.persist()`. The app skips its own
  localStorage save while `document.hidden`, which an automated tab usually is;
  `draw()` compensates, so this only bites if you call `updateScene` directly.
- **Elements silently missing** — check the console for `Duplicate id found`.
