<p align="center">
  <img src="docs/logo.svg" alt="lazr" width="132">
</p>

<h1 align="center">lazr</h1>

<p align="center">
  <b>A UI in 3 ms.</b> A screen model → real egui/eframe code → build → verification by running.<br>
  The model is written as line forms <em>or</em> S-expressions. Rust stays the HAL: window, memory, pixels.
</p>

<p align="center">
  <a href="README.md">Русский</a> · <b>English</b>
</p>

<p align="center">
  <a href="https://github.com/kostyk348/lazr/actions"><img src="https://github.com/kostyk348/lazr/actions/workflows/tests.yml/badge.svg" alt="CI"></a>
  <a href="https://kostyk348.github.io/lazr/index.en.html"><img src="https://img.shields.io/badge/site-lazr-ffb86b" alt="site"></a>
  <img src="https://img.shields.io/badge/tests-87%20green-39d353" alt="87 tests">
  <img src="https://img.shields.io/badge/dependencies-0%20in%20the%20tool-388bfd" alt="0 dependencies">
  <img src="https://img.shields.io/badge/demos-20%20models-ffb86b" alt="20 demos">
  <img src="https://img.shields.io/badge/license-MITPA--1.3-red.svg" alt="License: MITPA-1.3">
</p>

<p align="center">
  <img src="docs/capsule.png" alt="Planner: chips, soft shadow, own window frame" width="330">
  <img src="docs/video.png" alt="Cinema: real video through ffplay" width="330">
  <img src="docs/winamp.png" alt="Winamp: real playback through mpv over a unix socket" width="330">
</p>

<p align="center">
  <img src="docs/player.png" alt="Player — an app described entirely by a model" width="330">
  <img src="docs/clock.png" alt="Clock — the dial is drawn by the model's Rust code" width="330">
  <img src="docs/terminal.png" alt="Terminal on a monospaced font" width="330">
</p>

<p align="center">
  <sub>Player, Clock and Terminal — three styles, three apps, each one model file.
  More screenshots on <a href="https://kostyk348.github.io/lazr/index.en.html">the site</a>.</sub>
</p>

---

## Why it exists

Lazarus gives a human a canvas: drag a button, double-click, write a handler. **An agent does not need a
canvas** — it needs a semantic way to change the interface and a verifiable result. `lazr` is Lazarus for AI:

```
screen model (form.lazr / *.lisp)  →  real egui/eframe project  →  cargo build  →  verify
```

- **One edit — one fact.** `lazr add DIR button "Plus" --do "count += 1"` changes a model, not an 800-line file.
  Errors arrive as data: line, code, hint.
- **Types are checked before the build.** `append n 1` on an `int` field is the message "«n» is not a list, it is
  int" — not a panic a minute later.
- **Deterministic generation.** One model — one and the same text, so the generated code lives in git and diffs
  cleanly.
- **Verification by running.** `verify` builds the project, renders a headless frame and calls every action,
  printing the effect: `items: [] → ["milk"], done: 0 → 1`.
- **Live mode.** `lazr live FILE` executes the model right now: edit the file, the window follows — no rebuild.

## Speed (measured on this machine)

| Step | Time |
|---|---|
| model → code (`lazr lisp`) | **3 ms** |
| code → built app (warm cache) | **751 ms** |
| edit the model → rebuild | **410 ms** |
| check the actions (`live --check`) | **89 ms** |
| the whole lazr test suite | **18 ms** |
| very first egui build (empty target) | 17 s |

So the loop is: **edit the model, see the result half a second later** — not "restart the IDE and wait".

## Ten minutes to an app

```bash
git clone https://github.com/kostyk348/lazr && cd lazr
cargo install --path .

# 1. live model: edit the file, the window follows
lazr live examples/todo.lisp

# 2. model → real project, then launch it
lazr lisp examples/paint.lisp --to /tmp/paint
lazr run /tmp/paint

# 3. prove it works: build + frame + every action
lazr verify /tmp/paint

# 4. for an agent — the same over MCP
hermes mcp add lazr --command lazr --args mcp
```

## Who it is for

- **Agents and their operators** — when the interface must be edited by commands and verified without a human.
- **Rust GUI developers** tired of `ui.horizontal(|ui| { … })` for every row of layout.
- **People building internal tools**: dashboards, forms, panels, "an admin page in one evening".
- **People who refuse extra installs**: the tool is a single binary with zero dependencies.

## What already works

| | |
|---|---|
| Layout | `vbox`, `hbox`, `grid N`, `scroll`, `space`, `place` with absolute points, sizes and anchors |
| Style | size, weight, colour, padding, alignment, stretch; theme in one line (dark/light, accent, font, radius) |
| Widgets | `label`, `button`, `checkbox`, `text_input`, `slider`, `separator`, `space`, `list`, `card`, `icon`, `custom` |
| Icons | any external TTF: `icon-font "path.ttf"` + glyphs as code points `icon "\uf00c"` |
| State | `int`, `float`, `bool`, `string`, `list` (a list of strings with delete) |
| Logic | `if/else`, comparisons (strings included), arithmetic, `append/remove/clear`, `when … else` in layout |
| Verification | `verify`, `live --check`, `--problems`, `--trace`, two adversarial GUI scripts |
| Canonical text | `lazr fmt FILE\|DIR [--check]` — one meaning, one text, idempotent |
| Packaging | `lazr package` → binary + icon rendered from the logo + `.desktop` + `tar.gz` |
| For agents | an MCP server inside: 8 tools, `lazr mcp` |

## One model, two syntaxes

Line forms suit point edits by a human and the CLI; S-expressions suit a program building the model: one form is
one operation, no quoting or ordering traps, and a handler is a form that can be evaluated.

<table>
<tr><th>form.lazr</th><th>form.lisp</th></tr>
<tr><td><pre>
window "Counter" 420x260
state count int 0
label "Clicks: {count}" {size:22, bold}
button "Plus" do count += 1 {icon:play}
when count >= 3
  label "three already" {size:12, color:#39d353}
else
  label "not yet" {size:12, color:#8b949e}
</pre></td><td><pre>
(window "Counter" 420 260)
(state count int 0)
(label "Clicks: {count}" :size 22 :bold true)
(button "Plus" (set! count (+ count 1)) :icon "play")
(when (>= count 3)
  (label "three already" :size 12 :color "#39d353")
  (else (label "not yet" :size 12 :color "#8b949e")))
</pre></td></tr>
</table>

## Demos

Model → live application. Every demo is machine-checked: `--problems` = 0, `verify` = build + frame + actions.

| File | What it shows |
|---|---|
| `paint.lisp` | Paint: 8 tools, palette, undo, contour fill, files and system dialogs |
| `dashboard.lisp` | Dashboard: absolute `place` layout, anchors, theme, cards |
| `todo.lisp` / `.lazr` | Tasks: a list of strings, `append`/`remove`/`clear`, text input, counters |
| `checklist.lisp` / `.lazr` | Checklist: a row template with `{item}` and its own "remove" button, seeded items |
| `icons.lisp` | Font Awesome icons and cards: glyphs as code points, no images in the repo |
| `player.lisp` | Player (Frutiger Aero): a `rust-widget` visualiser, glyph transport, queue, volume |
| `cinema.lisp` | Cinema (dark): timeline, speed, subtitles, "watched" with gated panels |
| `terminal.lisp` | Terminal (CRT green): command log, input, row template, seeded list |

### How long each takes to build

| Demo | Model lines | Model → built app | `verify` |
|---|---|---|---|
| `player.lisp` | 46 | **732 ms** | 461 ms |
| `cinema.lisp` | 41 | **708 ms** | 426 ms |
| `terminal.lisp` | 24 | **700 ms** | 411 ms |

Measured on this machine with a warm shared build cache.

<p align="center">
  <img src="docs/player.png" alt="A player built from a model: visualiser, transport, queue" width="480">
</p>
| `gate.lisp` / `.lazr` | Access: string comparison and conditionally shown panels |
| `thermostat.lisp` | Thermostat: numbers, thresholds and `when … else` |
| `calc.lisp` | Budget: arithmetic in handlers (`*`, `/`), step slider |
| `settings.lisp` | Settings: light theme, checkbox, slider, text input, `do` with two assignments |
| `quiz.lisp` | Quiz: two counters, several actions in one button |
| `live-demo.lisp` / `.lazr` | Runtime showcase: edit the file, the window follows |
| `clock.lisp` | Clock: the dial is drawn entirely by the model's Rust code |
| `capsule.lisp` | Planner in CapsuleCraft style: `{pill}` chips, soft layered shadow, own window frame |
| `video.lisp` | Cinema: real video — `ffplay` spawned from the demo, own file via zenity |
| `winamp.lisp` | Winamp: a real player — `mpv` over a unix socket (position, pause, seek, volume), visualizer, playlist |

<p align="center">
  <img src="docs/gate.png" alt="Access: a panel gated by a condition" width="360">
  <img src="docs/thermostat.png" alt="Thermostat: thresholds and the else branch" width="360">
</p>
<p align="center">
  <img src="docs/checklist.png" alt="Checklist: a list row template" width="420">
</p>

Version history lives in [CHANGELOG.md](CHANGELOG.md).

Version history lives in [CHANGELOG.md](CHANGELOG.md).

## 42 styles out of the box

The repository ships `skills/design-styles/SKILL.md`: 42 named styles — Frutiger Aero, Aqua, Web 2.0,
Windows 95, Mac System 7, CRT green, Material 3, Neobrutalism, Cyberpunk, Nord, Catppuccin, Bauhaus and more —
each with a **ready theme line** you can paste into a model as is.

```
theme light accent:#00a2e8 panel:#e6f2f9 card:#ffffff muted:#2f4c5c font:14 spacing:8 round:12
```

Theme keys: `dark|light`, `accent`, `panel` (window fill), `card` (card fill), `muted` (secondary text and
lines), `font`, `spacing`, `round`. A style is data: one line in the model, zero changes in Rust.

What styles cannot do: lazr has no gradients, blur, shadows or textures — a style rests on palette, shape and
rhythm, not on effects. The skill states that limitation honestly.

## Window icon — without dependencies

```
window-icon "icon.png"
```

The PNG is decoded by **our own decoder** (`src/png.rs`): zlib with a full inflate (stored, fixed and
dynamic Huffman), all five row filters, colour types 0/2/3/4/6, 8- and 16-bit depth. No `image`, no `png`,
no `flate2` — only `std`, because pulling a dependency tree for 48×48 contradicts the zero-dependency rule.

At build time the icon is nearest-neighbour-resized to 48×48 and embedded as pixels in `egui::IconData`
(the decoder never ships into the app). Not supported: Adam7 interlacing — real icons do not use it, and a
silent substitution would be worse than an error.

Verified twice:
- `lazr png FILE --raw OUT` compared with `convert FILE rgba:-` — **byte-identical** for RGBA, RGB, palette
  and grayscale (24×24, 2304 bytes);
- a built window hands its icon to the window manager: `xprop -id <window> _NET_WM_ICON` prints `Icon (48 x 48)`.

## State between runs

An app has to remember data, not just draw it. One model line and every field persists:

```
store "~/.local/share/lazr/todo.store"
```

What the generated app does:

- **reads** the file at start and puts the values into the fields (no file — the model's initial values are used);
- **writes** on every state change: after an in-window action and after `--selftest`;
- writes **atomically** — temp file plus `rename`, so a torn write never corrupts the data;
- expands `~` to `HOME`, so the model is not tied to one machine;
- uses a simple portable format: `field<TAB>value`, lists joined by `\u{1f}`.

Verified by running: two `--selftest` runs in a row give `count: 1 → 2`, then `count: 2 → 3`, and the file holds `3`.
`lazr live --check` does the same: the live engine and the built app read the same file.

## Fonts, monospaced text and tooltips

Interface text is configurable from the model too:

```
font-family "/usr/share/fonts/TTF/DejaVuSansMono.ttf"

label "term@lazr" {mono, hint:"hover me"}
button "run" do runs += 1 {hint:"append the command to the log"}
```

| Key | Effect |
|---|---|
| `font-family "path.ttf"` | your own TTF for all text; inserted first into the proportional family, the built-in one stays as fallback (so Cyrillic never disappears) |
| `{mono}` | monospaced text for a single widget — terminals, code, retro |
| `{hint:"…"}` | hover tooltip on a label or a button |

A tooltip is part of the style, not a separate line, so it lives in the same braces: `{mono, hint:"…"}`.
Verified by screenshot: the "Terminal" demo is built on DejaVu Sans Mono and its command log is monospaced.

## Window: own frame and behaviour

The window is configured by the same keys in two spellings — inline on the `window` line, or as separate lines:

```
window "Player" 480 520 chrome:own topmost:yes drag-anywhere:yes min:420x460
```

| Key | Effect |
|---|---|
| `chrome:own` | no system frame: lazr draws the title strip itself — drag it, the cross closes the window |
| `resizable:no` | size is fixed |
| `topmost:yes` | window stays above others |
| `drag-anywhere:yes` | drag by any point of the body, not just the title |
| `transparent:yes` | a truly transparent window: the buffer clears to (0,0,0,0) and the background is not painted |
| `min:400x300`, `max:1400x1000` | size limits |

Verified by hand: a `chrome:own` window has no system title bar, the app draws both title and cross, and a
click on the cross terminates the process. `lazr live` does the same — the live frame matches the built app.

`transparent:yes` gives a real transparent window: `clear_color` returns `[0.0, 0.0, 0.0, 0.0]` and the
background is not painted. Verified by a screen capture: pixels of the transparent window **exactly match**
the desktop pixels (31,31,31 and 74,75,78 at two points), while the opaque window gives 10,12,16 there.

`center:yes` centres the window once, using `viewport().monitor_size`; both the generator and `lazr live` do it.
Verified by measurement: a 1920x1200 monitor with a 420x300 window gives position **750,450** — dead centre.

## Icons from an external font, and cards

Icons are not drawn into the repository: the model points at **any TTF** (Font Awesome, Material Symbols,
Bootstrap Icons) and takes glyphs from it. A glyph is written as a code point — private-use characters are
impossible to type by hand:

```lisp
(icon-font "/usr/share/fonts/TTF/fa-solid-900.ttf")
(card
  (hbox
    (icon "\uf00c" :size 20 :color "#39d353")
    (label "done" :size 15 :grow true)))
```

- `\uf00c` and `\u{1f600}` are decoded into the real character (`unescape`);
- `icon` without `icon-font` is a build error ("this icon needs a font"), not a tofu square;
- the font is loaded at startup (`ctx.add_font`, family `icons`), so the path stays a path instead of a
  compiled-in asset;
- `card` is a container with a fill, a border, rounding and padding, so cards on screen look like cards.

<p align="center">
  <img src="docs/icons.png" alt="Font Awesome icons in a model, plus cards" width="520">
</p>

## Lists and row templates

A `list` field is `Vec<String>`; `{items}` in text prints the count. Initial items are listed comma-separated
right in the declaration: `state items list "bread,milk"`.

A row can have a **template of its own**: ordinary widgets go inside `list`, `{item}` is the current row, and
`remove items` (no index) deletes exactly that row.

```lisp
(state items list "bread,milk")
(list :bind items :empty "empty"
  (hbox
    (label "• {item}" :size 15 :grow true)
    (button "remove" (remove items) :size 12 :icon delete)))
```

```
list -> items "empty"
  hbox
    label "• {item}" {size:15, grow}
    button "remove" do remove items {size:12, icon:delete}
```

`remove items` outside a row template is a clear build error ("works only in a list row template"), not a
runtime surprise.

## List operations

Three operations in handlers:

```lisp
(state items list)
(button "Add" (do (append items draft) (set! draft "")))
(button "Drop first" (remove items 0))
(button "Clear" (clear items))
(list :bind items "empty — add the first task")
```

Types are checked: `append n 1` on an `int` field is the error "«n» is not a list, it is int" — not a runtime
panic.

## Conditions

`when` is a container: children are drawn only while the condition holds; `else` is the other branch. The
condition is compiled by the same language as handlers, so type errors surface before the build.

```lisp
(when (>= score 3) (label "great" :color "#39d353"))
(when (!= code "42") (label "closed" :color "#e5484d"))
(when agree (label "consent given"))
```

```
when temp >= limit
  label "hot" {size:22, color:#e5484d}
else
  label "normal" {size:22, color:#39d353}
```

Comparisons: `> < >= <= == !=`, strings included (`code == "42"`), and a bare boolean field (`when agree`).

## Verification — three facts, not a promise

```bash
lazr verify DIR            # build + headless frame + every action, with the effect
lazr live FILE --check     # "Plus": count: 0 → 1 — actions really apply
lazr live FILE --problems  # what the runtime did not understand (0 — all clear)
lazr live FILE --trace     # click "Plus": count: 0 → 1 — click tracing in the window
```

`verify` prints **what changed**, not "ok":

```
$ lazr verify /tmp/ci-todo
build: ok
headless ok: 11 shapes, 11 widgets in the model
action "Add": items: [] → [""]
action "Done": done: 0 → 1
action "Clear": items: [""] → []
selftest ok: 4 actions
result: verified
```

Two adversarial scripts cover the GUI: `scripts/check-paint.py` (contour → fill → pixels → file → read) and
`scripts/adversarial-paint.py` (6 attacks: Ctrl+Z on an empty history, 12 fast clicks, resize, …).

## Packaging

```console
$ lazr package /tmp/paint --release
binary: /tmp/paint/dist/kraski
icon:   /tmp/paint/dist/icon.png      # rendered from docs/logo.svg
entry:  /tmp/paint/dist/kraski.desktop
archive:/tmp/paint/dist/kraski-release.tar.gz
```

## MCP

`lazr mcp` — JSON-RPC over stdin/stdout, eight tools:

| tool | what it does |
|---|---|
| `form_new` | create a project (model + app) |
| `form_state` | declare a state field |
| `form_add` | add a widget (kind, text, bind, action, container) |
| `form_show` | print the model as text |
| `form_widgets` | list widgets with paths `/0/1` |
| `form_generate` | regenerate Rust |
| `form_build` | build and return the log tail |
| `form_headless` | run one frame and return the shape count |

Answers are always JSON; errors are `isError: true` with a code and a hint so an agent can fix itself.

## How it differs

| Tool | What it does | What it lacks |
|---|---|---|
| **Slint** (1.17+) | built-in MCP: inspects the running window tree, clicks, screenshots, headless | that is **inspection and control**, not authorship: the UI is still written in `.slint` by hand or by an agent |
| **Ruxel Studio** (VS Code) | two-way code/canvas editing for iced/egui/slint/dioxus | lives in the editor, no MCP, no verification by execution |
| **iced** (`comet`, `cargo-hot`) | debugger and hot reload | for a human, not for an agent |
| **Lazarus/Delphi** | components, events, `.lfm` as a form model | not Rust, no MCP, verification only by a human |
| **lazr** | model + named operations + deterministic generation + verification by build, frame and action runs + MCP | young: no installer or signature, `custom` requires a build |

## What is missing (honestly)

- **A custom widget in live mode.** `custom` is Rust code, so `lazr live` draws an honest "needs a build"
  placeholder instead of silently skipping it.
- **Lazarus-grade layout.** Absolute points and two anchors exist; percentages, Qt-style edge constraints and
  reflow on resize do not.
- **CSS-grade styles.** Custom font files, shadows and background images are absent.
- **Handlers beyond expressions.** No function calls or nested structures — that moves into `rust widget`, and
  then it is no longer the model.
- **Model history.** Git exists; built-in undo and model branching do not.
- **Packaging.** No installer and no signature: a signature needs keys, not a config checkbox.
- **List row templates.** A list row is text plus "✖"; a custom row template (checkbox, buttons) is planned.

## Install

```console
$ cargo install --path .          # or: cargo build --release && cp target/release/lazr ~/.local/bin/
$ lazr new hello --title "Hello" --size 420x260
$ lazr state hello count int 0
$ lazr add hello label "Clicks: {count}"
$ lazr add hello button "Plus" --do "count += 1" --style "icon:play, key:ctrl+plus"
$ lazr verify hello
```

A shared `CARGO_TARGET_DIR` (`LAZR_TARGET_DIR`, defaults to `~/.cache/lazr/target`) saves minutes: the agent does
not recompile egui on every step.

## Development

```bash
cargo test              # 51 tests: model, layout, theme, action language, lists, when/else, S-expressions, codegen
cargo run -- demo       # end-to-end: model → code → build → headless
cargo run -- live examples/todo.lisp   # live model
```

License: MITPA-1.3.
