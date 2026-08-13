# whiteboard

An [agent skill](https://www.skills.sh) that lets a coding agent **draw on a real
Excalidraw whiteboard**. Say *"show me on the whiteboard"* and the diagram appears
in your browser.

![demo](docs/demo.jpg)

It does not drag a mouse around the canvas. It runs Excalidraw locally as a dev
build, which exposes a `window.h` debug handle, then pushes elements straight
through Excalidraw's own `convertToExcalidrawElements` + `updateScene` API. Labels,
text measurement and arrow binding are handled by Excalidraw itself, so the output
is a genuine, editable `.excalidraw` scene — bound arrows re-route when you drag
the shapes.

**A new subject gets a new board; within a board, drawing always appends.** Ask
about something else and you get a fresh canvas, with the old one filed away, not
overwritten. Nothing is ever erased unless you ask for it — see
[Boards](#boards).

## Install

```bash
npx skills add nicoloboschi/swe-skills/whiteboard
```

Works with Claude Code, Cursor, Codex, opencode and the other clients the
[`skills` CLI](https://github.com/vercel-labs/skills) supports.

Or install manually — clone anywhere and symlink into your agent's skills dir:

```bash
git clone https://github.com/nicoloboschi/swe-skills.git ~/dev/swe-skills
ln -s ~/dev/swe-skills/skills/whiteboard ~/.claude/skills/whiteboard
```

## Requirements

**1. A browser-automation tool.** The agent needs to evaluate JavaScript in a tab.
Built against [Claude in Chrome](https://www.anthropic.com/claude-in-chrome)
(`mcp__claude-in-chrome__*`); any MCP server offering navigate + execute-JS +
screenshot works, but the skill's tool names would need adjusting.

**2. A local Excalidraw clone**, installed once:

```bash
git clone https://github.com/excalidraw/excalidraw.git ~/dev/excalidraw
cd ~/dev/excalidraw && corepack enable && yarn install
```

It must run as a **dev** build — production builds do not expose `window.h`.
You never start it yourself; the skill does, on demand.

Node 22+ and yarn 1 (via corepack) are what it was built against.

## Usage

Just ask:

> show me the auth flow on the whiteboard

> draw the ingestion pipeline

> add a Redis cache between the API and the database

The agent will start the server if needed, open/reuse a tab at
`http://localhost:3999`, draw, and show you a screenshot.

## Boards

Excalidraw has no tabs, pages or sheets of its own — one scene per origin, and
extra browser tabs just sync to that same scene (multiple boards is an Excalidraw+
feature). So the skill adds them:

```js
wb.new("auth-flow")     // file the current board away, empty canvas
wb.open("auth-flow")    // bring one back
wb.boards()             // [{name, elements, updated, active}, ...]
```

Each board is an entry in the browser's own storage, so switching is instant, no
data passes through the agent, and boards survive a restart. `new` and `open`
always stash the outgoing board first — switching cannot lose work.

Within a board, every `wb.draw()` call **appends**. There is no replace mode: the
option that used to do it (`append: false`) now throws, because silently wiping a
board someone had been building on is not a recoverable mistake. A batch is
translated to start below the existing content (`place: "below"`, 120px gap), so
the agent draws at whatever coordinates are convenient and it lands in free space.
`place: "right"` puts it beside instead; `place: null` uses literal coordinates,
which is how you draw *into* an existing diagram.

Removing is explicit and separate, and the agent only does it when you ask:

```js
wb.remove(["api", "db"])   // drop specific elements
wb.clear()                 // empty the active board
```

### Saving a board to disk

Boards live in the browser until you ask for a file:

> save that board

The agent reads the scene out with `wb.scene()` and writes
`~/whiteboards/<board>.excalidraw` — a genuine Excalidraw file you can open at
excalidraw.com, in the desktop app, or with `wb.open("<board>")` on another
machine. It is not automatic because a scene is ~660 bytes per element, so a
busy board is tens of KB through the agent's context for no benefit.

## Keep the tab in front

Chrome throttles background tabs. After a few minutes hidden, every `await` in the
page stalls — the bootstrap's dynamic `import` never resolves and the agent's JS
call times out reporting the page as busy. Excalidraw also skips its own
localStorage save while the tab is hidden.

The skill checks `document.visibilityState` before bootstrapping and refuses with
a clear message rather than hanging, but the fix is the same either way: leave the
whiteboard tab visible. It is a whiteboard — you are meant to be looking at it.

## Configuration

| env var | default | meaning |
|---|---|---|
| `WHITEBOARD_PORT` | `3999` | port the whiteboard is pinned to |
| `EXCALIDRAW_REPO` | `~/dev/excalidraw` | path to the excalidraw clone |
| `WHITEBOARD_DIR` | `~/whiteboards` | where saved `.excalidraw` board files go |

The port is **fixed and strict** (`vite --strictPort`) rather than auto-selected.
Vite normally walks upward past occupied ports, which means the URL changes between
runs and the agent has to discover it every time. Pinning makes the whiteboard live
at one predictable address, and if something else holds the port the script says so
instead of quietly starting a server somewhere else.

## The drawing API

The skill injects `window.wb` into the page:

```js
wb.draw(skeletons, { place = "below", fit = true })  // -> { added, total, offset }
wb.new(name) / wb.open(name)                         // switch boards
wb.boards() / wb.board()                             // what exists / what's active
wb.scene()                                           // active board as .excalidraw JSON
wb.list()                                            // what's on the active board
wb.bounds()                                          // bounding box, or null if empty
wb.remove(ids)                                       // delete by id
wb.clear()                                           // empty the active board
wb.zoomFit()                                         // zoom to fit
wb.persist()                                         // force-save to localStorage
```

Elements use Excalidraw's
[`ExcalidrawElementSkeleton`](https://github.com/excalidraw/excalidraw/blob/master/packages/element/src/transform.ts)
format:

```js
wb.draw([
  { type: "rectangle", id: "client", x: 100, y: 100, width: 180, height: 90,
    backgroundColor: "#a5d8ff", strokeColor: "#1971c2", fillStyle: "solid",
    roundness: { type: 3 }, label: { text: "Client", fontSize: 18 } },
  { type: "rectangle", id: "api", x: 400, y: 100, width: 180, height: 90,
    backgroundColor: "#b2f2bb", strokeColor: "#2f9e44", fillStyle: "solid",
    roundness: { type: 3 }, label: { text: "API", fontSize: 18 } },
  { type: "arrow", x: 290, y: 145, width: 100, height: 0,
    start: { id: "client" }, end: { id: "api" }, label: { text: "HTTP" } },
])
```

`reference.md` is the cheat sheet the agent reads: shapes, arrows, frames, styling
and a palette.

## Gotchas this handles for you

Things that fail *silently* in the raw API, which the skill turns into loud errors
or fixes outright:

- **Arrow bindings are per-call.** `start: { id: "x" }` only resolves against
  elements listed in the *same* `convertToExcalidrawElements` call. Referencing a
  shape already on the canvas leaves an unbound arrow floating in place, with no
  error. `wb.draw` validates this and throws.
- **Appended diagrams landed on top of each other.** Coordinates are absolute and
  there is no auto-layout, so a second drawing at the same `x`/`y` overlaps the
  first. `place: "below"` offsets each batch past the current bounding box.
- **Drawings didn't survive a reload.** Excalidraw-app saves to localStorage from
  its `onChange` handler, which bails while `document.hidden`. `wb.draw` flushes
  explicitly — comparing element *ids*, not counts, because the app's own save
  keeps deleted elements as tombstones and a count check never matches.
- **The page appears frozen.** A hidden tab is throttled by Chrome and every
  `await` stalls, which surfaces as "the renderer may be frozen". The bootstrap
  refuses to run on a hidden tab instead of hanging for a minute.
- **IDs are regenerated by default**, so `wb.remove("api")` could never work.
  The skill pins them (`regenerateIds: false`).
- **Vite only serves modules under its own root**, so `/packages/excalidraw/…`
  does not resolve from the page. The import goes through vite's `/@fs` prefix
  plus the clone's absolute path, which needs no file staged anywhere.
- **`open: true`** in excalidraw's vite config pops a browser tab on every start.
  Suppressed with `--no-open`.

## What's in it

```
skills/whiteboard/
  SKILL.md       # the procedure, the server commands, and the window.wb source
  README.md      # this file
  reference.md   # element format cheat sheet: shapes, arrows, frames, palette
  docs/          # the image above
```

Markdown, only. The drawing API is a JavaScript block inside `SKILL.md` that the
agent pastes into the page — nothing is installed into your excalidraw clone, and
nothing runs that isn't visible in the skill.
