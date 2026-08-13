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

## Boards: a new canvas per subject

Excalidraw itself has no tabs, pages or sheets — one scene per origin, and extra
browser tabs sync to that same scene. This skill adds boards on top: **a new
subject gets a fresh canvas, and the old one is filed away, never erased.**

```js
await wb.new("auth-flow")     // file the current board away, empty canvas
await wb.open("auth-flow")    // bring one back
wb.boards()                   // what exists, and which is active
```

- **A new drawing request means `wb.new(<subject>)` first, then draw.** Do not ask
  whether to clear — `new` never destroys anything, it stores the outgoing board.
- **Within a board, `wb.draw()` always appends.** There is no replace mode
  (`{ append: false }` throws), and batches are placed **below** what is already
  there (`place: "below"`, the default), so author coordinates from wherever is
  convenient and they land in free space.
- **The user extending what they are looking at stays on the board**: no `new`,
  just draw, or `place: null` to land inside an existing diagram.
- `wb.clear()` and `wb.remove()` are the only things that erase, and you call them
  **only when the user explicitly asks** ("clear the whiteboard", "remove the cache
  box", "redraw that diagram"). A new subject is not an instruction to erase.

Boards live in the browser's own storage and survive restarts. Writing one to disk
as a real `.excalidraw` file is a separate, explicit step — see step 6.

## The tab must be in the foreground

**Chrome throttles hidden tabs.** After a few minutes in the background, every
`await` in the page stalls — the bootstrap's dynamic `import` never resolves, and
the JS call just times out with the page reported as "busy". Excalidraw also skips
its own localStorage save while `document.hidden`.

So: make the whiteboard tab the **active** tab before running anything, and keep it
that way. It is a whiteboard — the user is meant to be looking at it. The bootstrap
below refuses to run when the tab is hidden, which is a fast, clear failure instead
of a 45-second timeout. If a JS call ever does time out, this is the first thing to
check: `document.visibilityState` (a synchronous eval still works).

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

## 2. Get a tab on the whiteboard, in front

Call `tabs_context_mcp` first; reuse a tab already on `http://localhost:3999`,
otherwise `tabs_create_mcp` + `navigate`. Keep the tab id and **do not close it** —
the user is looking at it. If a later call says the tab is gone, re-run
`tabs_context_mcp` and redo steps 2–3; the canvas is restored from localStorage,
so nothing is lost.

Then make sure it is the **active** tab (see the section above — a hidden tab
stalls every `await`). One synchronous check tells you:

```js
document.visibilityState
```

`"hidden"` means bring it to the front — `navigate` to the same URL usually does
it; otherwise ask the user to click the tab. Do not start drawing until this reads
`"visible"`.

## 3. Bootstrap the page

Run this with `javascript_tool` **before every drawing session** — page state dies
on reload, so never assume it stuck. Set `REPO` to the excalidraw clone and
`BOARDS` to where board files are kept (`~/whiteboards` unless the user says
otherwise). It defines `window.wb`.

```js
const REPO = "/Users/you/dev/excalidraw";   // absolute path to the clone
const BOARDS = "/Users/you/whiteboards";    // where .excalidraw files are kept
if (document.hidden) {
  throw new Error("whiteboard tab is hidden — Chrome throttles it and every await stalls. Bring it to the front, then retry.");
}
const { convertToExcalidrawElements, CaptureUpdateAction } =
  await import(`/@fs${REPO}/packages/excalidraw/index.tsx`);
if (!window.h?.app) throw new Error("window.h missing — this tab is not the Excalidraw DEV server");

const live = () => window.h.elements.filter((e) => !e.isDeleted);
const KEY = "wb:board:", CUR = "wb:current";
const slug = (n) => String(n).trim().toLowerCase().replace(/[^a-z0-9]+/g, "-").replace(/^-|-$/g, "") || "board";

// The app saves to localStorage from its onChange handler, which bails while
// document.hidden. Flush explicitly, or the drawing is gone on the next reload.
// Compare ids, not counts: the app's own save keeps deleted elements as
// tombstones, so a length check never matches and would always fall through.
const persist = async () => {
  const els = live();
  try {
    const { LocalData } = await import(`/@fs${REPO}/excalidraw-app/data/LocalData.ts`);
    LocalData._save(els, window.h.state, {}, () => {});
    LocalData.flushSave();
    const ids = new Set(JSON.parse(localStorage.getItem("excalidraw") || "[]").map((e) => e.id));
    if (els.every((e) => ids.has(e.id))) return "app";
  } catch {}
  localStorage.setItem("excalidraw", JSON.stringify(els));
  return "direct";
};

const commit = async (elements) => {
  window.h.app.updateScene({ elements, captureUpdate: CaptureUpdateAction?.IMMEDIATELY });
  return persist();
};

// --- boards -------------------------------------------------------------
// The active board is the app's own scene; every other board is a localStorage
// entry. Switching always stashes first, so no board is ever lost by switching.
const current = () => localStorage.getItem(CUR) || "scratch";

const stash = () => {
  const els = live();
  if (!els.length) return current();
  localStorage.setItem(KEY + current(), JSON.stringify({ name: current(), updated: Date.now(), elements: els }));
  return current();
};

const boards = () => Object.keys(localStorage).filter((k) => k.startsWith(KEY)).map((k) => {
  const b = JSON.parse(localStorage.getItem(k));
  return { name: b.name, elements: b.elements.length, updated: new Date(b.updated).toISOString().slice(0, 16),
           active: b.name === current() };
}).sort((a, b) => a.name.localeCompare(b.name));

const openBoard = async (name) => {
  const s = slug(name);
  if (s === current()) return { board: s, elements: live().length, from: "active" };
  stash();
  let els = null, from = "storage";
  const local = localStorage.getItem(KEY + s);
  if (local) {
    els = JSON.parse(local).elements;
  } else {
    // Fall back to a .excalidraw file on disk, served through vite's /@fs route.
    const res = await fetch(`/@fs${BOARDS}/${s}.excalidraw`).catch(() => null);
    if (!res?.ok) throw new Error(`no board "${s}" in storage or ${BOARDS}/${s}.excalidraw`);
    els = ((await res.json()).elements || []).filter((e) => !e.isDeleted);
    from = "file";
  }
  localStorage.setItem(CUR, s);
  await commit(els);
  zoomFit();
  return { board: s, elements: els.length, from };
};

const newBoard = async (name) => {
  const s = slug(name);
  if (localStorage.getItem(KEY + s) && s !== current()) {
    throw new Error(`board "${s}" already exists — wb.open("${s}") to continue it, or pick another name`);
  }
  const filed = live().length ? stash() : null;
  localStorage.setItem(CUR, s);
  await commit([]);
  return { board: s, filed };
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

// A real .excalidraw file, for writing the active board to disk. ~660 bytes per
// element, so this passes through you — only call it when asked to save.
const scene = () => JSON.stringify({
  type: "excalidraw", version: 2, source: "whiteboard-skill",
  elements: live(), appState: { viewBackgroundColor: "#ffffff" }, files: {},
});

window.wb = {
  draw, bounds, zoomFit, persist, boards, scene,
  board: current,
  new: newBoard,
  open: openBoard,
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

## 4. Pick the board, then draw

A new subject gets its own canvas. Name the board after the subject, not the date:

```js
await wb.new("auth-flow")   // -> { board: "auth-flow", filed: "ingestion-pipeline" }
```

Skip this only when the user is extending the board they are looking at. Check
`wb.board()` / `wb.boards()` if you are unsure which one is active.

Then one `draw()` call for the whole diagram, appended below whatever the board
already holds:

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

## 6. Saving a board to disk (only when asked)

Boards live in the browser. When the user wants a file — to keep, share, commit,
or open elsewhere — you are the courier: read the scene out and write it.

```js
wb.scene()   // the .excalidraw JSON for the active board
```

Write that string to `~/whiteboards/<board>.excalidraw` with your file tool. It is
a genuine Excalidraw file: openable at excalidraw.com, in the desktop app, or by
`wb.open("<board>")` on a machine with no localStorage copy.

**Do not do this after every drawing.** A scene is ~660 bytes per element, so a
two-diagram board is ~40KB of JSON through your context. Boards already survive
restarts without it.

## API on the page

| call | does |
|---|---|
| `wb.draw(skeletons, { place = "below", fit = true })` | append elements to the active board. `place`: `"below"` \| `"right"` \| `null` (literal coordinates). Returns `{added, total, offset}` |
| `wb.new(name)` | file the active board away, start an empty one. Throws if the name exists |
| `wb.open(name)` | switch to a board — from storage, or a `.excalidraw` file on disk |
| `wb.boards()` | every board: `{name, elements, updated, active}` |
| `wb.board()` | the active board's name |
| `wb.scene()` | the active board as `.excalidraw` JSON, for writing to disk |
| `wb.list()` | elements on the active board as `{id, type, x, y, w, h, text}` — use before editing |
| `wb.bounds()` | bounding box of the active board, or `null` if empty |
| `wb.remove(ids)` | delete by id — **only on an explicit request** |
| `wb.clear()` | empty the active board — **only on an explicit request** |
| `wb.zoomFit()` | zoom to fit (Shift+1) |
| `wb.persist()` | force-save to localStorage (`draw` already does this) |

Switching boards always stashes the outgoing one first, so `new` and `open` cannot
lose work. `clear` and `remove` are the only calls that destroy anything. An empty
board is not stored, so a fresh `wb.new()` shows up in `wb.board()` but not in
`wb.boards()` until something is drawn on it.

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

- **A new subject means `wb.new(<subject>)`, then draw.** Do not clear, and do not
  ask whether to clear — filing the old board away is not destructive.
- **A follow-up to what is on screen means no `new`** — just draw; it appends
  below. "Also show the cache", "add retries to that" are follow-ups.
- **Extending an existing diagram**: `wb.list()` first to see the real ids and
  coordinates, then `draw(..., { place: null })` so your coordinates are taken
  literally and the additions land inside that diagram. New arrows still cannot
  bind to shapes from an earlier call — to rewire a diagram, `wb.remove()` its ids
  and redraw the whole thing in one call.
- **Redrawing after a mistake** (overlaps, wrong layout): `wb.remove()` the ids
  you just added — yours, not the user's — then draw again.
- `wb.clear()` only when the user asks for a blank board, in those words. On a
  board that is not yours to empty, `wb.new()` is almost always what they meant.
- Use `wb.bounds()` to see where your batch will land, or to title a diagram above
  itself with `place: null`.
- Lay out on a grid, ~60–80px between boxes. There is no auto-layout, so sloppy
  coordinates give overlapping arrows.
- Boards survive restarts, so the canvas may already hold the user's own work from
  a previous session. Appending, and filing rather than clearing, keeps it safe.

## When it breaks

- **The JS call times out** ("renderer may be frozen", "page is busy") — the tab is
  hidden and Chrome has throttled it, so every `await` stalls. A synchronous eval
  still works: check `document.visibilityState`, bring the tab to the front, retry.
  Nothing is lost; the scene is still in localStorage.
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
  localStorage save while `document.hidden`; `draw()` compensates, so this only
  bites if you call `updateScene` directly.
- **Removed elements come back after a reload** — the app's own debounced save can
  flush a snapshot taken *before* your removal and overwrite it. Re-issue the
  removal with the tab in front, then confirm with `wb.list()`.
- **Elements silently missing** — check the console for `Duplicate id found`.
- **`board "x" already exists`** — `wb.open("x")` to continue it, or name the new
  one differently. `new` refuses to overwrite a board.
