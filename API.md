# Architecture and module contracts

Bloodbar is a Blood `0.0.28` workspace (`workspace.blood`) with the application
package in `app/`. Every source file uses `namespace bloodbar`. Shared
primitives live in `app/src/api.blood`; module-specific notes are in
[`DATA.md`](DATA.md), [`WIDGETS.md`](WIDGETS.md), and [`TRAY.md`](TRAY.md).

`main.blood` provides the capability services required by the modules:

```blood
provide { std.sys.Host, std.os.Libc, std.Unsafe, wayland.C, UiC, Xkb, TrayC }
```

Any function calling `ui.*` must declare `needs { bloodbar.UiC }` and callers
must already have `UiC` in scope. Functions using `std.sys.Host` services
(`Env`, `Fs`, `Process`, `Stdio`, `Clock`) declare the specific service in
`needs`. Keep long-running work out of the main loop: run short-timeout commands
from `tick` functions and cache results.

## Shared primitives (`app/src/api.blood`)

```blood
pub struct Color { pub r: f64, pub g: f64, pub b: f64, pub a: f64 } // 0..1
pub struct Rect  { pub x: f64, pub y: f64, pub w: f64, pub h: f64 }
pub struct Size  { pub w: f64, pub h: f64 }

pub struct Image {                 // straight-alpha RGBA, row-major, 4 bytes/pixel
    pub width: u32
    pub height: u32
    pub pixels: Vec<u8>            // len == width * height * 4
}

@derive(Copy)
pub enum EventKind { Move, Press, Release, Scroll, Key, Text, Leave }

pub struct Event {
    pub kind: EventKind
    pub x: f64                     // local x in the target rect
    pub y: f64                     // local y in the target rect
    pub button: u32                // 1 left, 2 middle, 3 right
    pub delta: f64                 // scroll notches, positive = up
    pub key: u32                   // XKB keysym
    pub modifiers: u32             // bit 0 Shift, 1 Ctrl, 2 Alt, 3 Super
    pub text: str                  // EventKind.Text: UTF-8 text
}

@derive(Copy)
pub enum ActionKind { Exec, CopyText, Notify }

pub struct Action {
    pub kind: ActionKind
    pub program: str
    pub args: Vec<str>
    pub title: str
    pub body: str
    pub text: str
}

pub struct Actions { pub items: Vec<Action> }
pub fn actions.new() -> Actions
pub fn actions.exec(mut a: Actions, program: str, args: Vec<str>)
pub fn actions.copy(mut a: Actions, text: str)
pub fn actions.notify(mut a: Actions, title: str, body: str)

pub struct Theme {
    pub font: str                  // "Iosevka Nerd Font Mono"
    pub symbol_font: str           // "Iosevka Nerd Font"
    pub font_size: f64             // 14
    pub height: f64                // 34
    pub margin: f64                // 10
    pub background: Color
    pub popup: Color
    pub border: Color
    pub text: Color
    pub bright: Color
    pub secondary: Color
    pub dim: Color
    pub hover: Color
    pub selected: Color
    pub attention: Color
}

pub fn theme.default() -> Theme
```

The main loop executes returned actions after dispatching an event:
`Exec` spawns a detached process, `CopyText` writes through `wl-copy`, and
`Notify` runs `notify-send`. Clipboard contents are never logged.

## Configuration (`app/src/config.blood`)

`Config` holds the parsed `Theme`, optional `LayoutConfig` (`left`, `center`,
`right` module lists), optional `widget_menu` page list, config path, socket
path, and reload state. Paths resolve in the order CLI, `$BLOODBAR_CONFIG`,
`$XDG_CONFIG_HOME/bloodbar/config.json`, then
`$HOME/.config/bloodbar/config.json`. Socket paths resolve in the order CLI,
`$BLOODBAR_IPC`, JSON `ipcSocket`, then `$XDG_RUNTIME_DIR/bloodbar.sock`
(falling back to `/tmp/bloodbar.sock`).

`config.init`, `config.tick`, `config.parse`, `config.resolve_path`, and
`config.resolve_socket` manage loading and live reload. Unrelated fields are
preserved when a config omits them; invalid JSON or schema keeps the last good
config. Layout ids are `workspaces`, `title`, `clock`, `cpu`, `memory`,
`disk`, `summary`, `timer`, `media`, `microphone`, `widgets`, `audio`,
`network`, `tray`, and `divider`. Except for repeated `divider`, ids may appear
once across all three sections. Widget menu labels are `Hardware`, `Network`,
`Media`, `Focus timer`, `Microphone`, `Clipboard`, and `Notifications`, each
at most once.

## Drawing (`app/src/ui.blood`)

`Painter` is an opaque Cairo/Pango wrapper created by `ui.scratch_new()` or per
surface by `platform`. Coordinates are surface-local CSS pixels already
scaled by the monitor scale.

```blood
pub fn ui.rect(p: Painter, x: f64, y: f64, w: f64, h: f64, color: Color)
pub fn ui.border(p: Painter, x: f64, y: f64, w: f64, h: f64, color: Color, width: f64)
pub fn ui.line(p: Painter, x1: f64, y1: f64, x2: f64, y2: f64, color: Color, width: f64)
pub fn ui.clip(p: Painter, x: f64, y: f64, w: f64, h: f64)
pub fn ui.unclip(p: Painter)
pub fn ui.image(p: Painter, x: f64, y: f64, w: f64, h: f64, image: Image)

pub fn ui.text(p: Painter, theme: Theme, x: f64, y: f64, text: str, size: f64, color: Color, symbol: bool, bold: bool) -> Size
pub fn ui.text_width(p: Painter, theme: Theme, text: str, size: f64, symbol: bool, bold: bool) -> f64
pub fn ui.text_height(p: Painter, theme: Theme, text: str, size: f64, symbol: bool, bold: bool) -> f64
pub fn ui.text_wrap(p: Painter, theme: Theme, x: f64, y: f64, w: f64, text: str, size: f64, color: Color, bold: bool) -> f64
pub fn ui.text_elide(p: Painter, theme: Theme, x: f64, y: f64, w: f64, text: str, size: f64, color: Color, symbol: bool, bold: bool) -> f64
pub fn ui.wrap_height(p: Painter, theme: Theme, w: f64, text: str, size: f64, bold: bool) -> f64
pub fn ui.line_height(p: Painter, theme: Theme, size: f64, bold: bool) -> f64
pub fn ui.meter(p: Painter, theme: Theme, rect: Rect, title: str, value: str, samples: Vec[Option[f64]], ceiling: f64)
```

Layout metrics: bar buttons are 26 px high, horizontal padding 10 px,
icon/text gap 7 px, default text 14 px. Popups use `theme.popup` fill, 1 px
`theme.border`, 14 px inner padding, and square corners. The popup content
surface clips to the popup rectangle.

## Layout and platform

`layout.blood` builds a `BarLayout` per bar surface from the current data,
widgets, tray, workspaces, title, popup state, and optional `LayoutConfig`.
Automatic layout keeps the clock centered and applies compact/narrow budgets
at 1200/900 px. Custom layout places named modules in left/center/right
sections in order; `divider` renders a separator and is repeatable. Hit
testing returns `HitResult { kind, index, rect }`. Tooltip and popup drawing
use the theme's popup surface.

`platform.blood` owns the Wayland display, registry, shared memory buffers,
layer-shell bar/popup/tooltip surfaces, xkb keyboard state, pointer events,
cursor image, and monitor hotplug/scale updates. One bar surface is created per
`wl_output`. Popup surfaces use on-demand keyboard focus on layer-shell v4+
(older protocol versions use exclusive keyboard focus) and close on Escape,
focus loss, or dismissal by main.

## System data (`app/src/data.blood`)

`SystemData` contains the latest readings plus 30 recent `Sample` entries. The
public contract includes CPU/memory/disk percentages, disk/memory byte
counters, wired network interface/state/addresses and byte rates, optional GPU
percentage, temperature list, `AudioState`, and a `changed` flag indicating
visible state changes. `data.init` performs initial reads; `data.tick` is
called from the main loop and internally throttles refreshes:

- CPU/memory/disk/GPU/temperatures/traffic: every 2 s (CPU waits ~250 ms after
  init for a baseline).
- Network interface selection and addresses: every 5 s.
- Audio via `pactl`: every 2 s.
- Readings older than 10 s set `available = false`.

Audio helpers send `pactl` commands and update state optimistically; the next
sample reconciles. The audio popup is owned by this module and exposes
`data.audio_popup_size`, `data.draw_audio_popup`, and
`data.audio_popup_event`.

`HyprState` / `HyprWorkspace` / `HyprMonitor` track Hyprland workspaces, windows,
monitors, urgency, and active-window metadata from the Hyprland command and
event sockets. Public accessors are `data.hypr_workspaces_for_monitor`,
`data.hypr_active_workspace`, `data.hypr_monitor`, `data.hypr_title_for_monitor`,
and `data.hypr_activate_workspace`; `data.hypr_event_fd` integrates the event
socket into the main poll loop.

`data.media_*` is an optional standalone MPRIS helper API (`media_init`,
`media_tick`, `media_current`, playback/seek actions). The default widget UI
uses its own `playerctl` polling in `widgets.blood`; do not drive both into the
same state.

## Widgets (`app/src/widgets.blood`)

`WidgetsState` holds focus timer state, in-memory clipboard history and watcher
state, microphone state, current media player, notification history,
Do Not Disturb state, active popup page, configured `menu_pages`, and UI/search
state. `widgets.init` creates the initial state (clipboard capture enabled).
`widgets.sync_data` copies authoritative microphone fields from `SystemData`.
`widgets.set_menu` applies the optional configured page list. `widgets.tick`
advances the timer, clipboard watcher, media polling, and notification polling
when needed.

The widget popup is 350 px wide with 322 px content width. Public functions are
`widgets.popup_height`, `widgets.draw_popup`, and `widgets.popup_event` (events
are popup-relative and return `true` to close). Pages are `Hardware`, `Network`,
`Media`, `Focus timer`, `Microphone`, `Clipboard`, and `Notifications`; `""`
is the menu. The menu uses `menu_pages` order and opens pages by name.

Clipboard history keeps up to 30 distinct, non-whitespace text items of at most
16 KiB in memory, newest first. The watcher uses `wl-paste --type text
--watch` piped through a `python3` filter and honors only
`CLIPBOARD_STATE=data`. Clear drops history and pending stream data without
changing the system clipboard. Clipboard data is never logged and automated
tests never read real clipboard contents.

## Tray (`app/src/tray.blood`)

`TrayState` holds discovered StatusNotifierItems in stable order, menu state,
and private libdbus reply tracking. `tray.init`, `tray.tick`, `tray.item_size`,
`tray.draw_item`, `tray.click`, `tray.scroll`, `tray.popup_open`,
`tray.popup_size`, `tray.draw_popup`, and `tray.popup_event` form the public
interface. Left click activates, right click opens DBusMenu, middle click sends
secondary activation, and scroll forwards to the SNI item. Passive items are
not drawn in the bar; attention items use the attention style. Tray internals,
icon lookup rules, and limitations are in [`TRAY.md`](TRAY.md).

## Testing

Module tests live beside their modules in `app/src/*_tests.blood` with the same
`namespace bloodbar`. Pure parsing, formatting, layout math, clipboard bounds,
timer logic, IPC socket safety, config reload, tray parsing/icons, and calendar
math are covered without touching the live clipboard or desktop actions. Run
`blood check app` and `blood test app` from the repository root.
