# Bloodbar

Bloodbar is a native Wayland top bar for Hyprland, written in Blood. It uses
the layer-shell protocol to reserve space on each monitor and draws the bar
and popups with Cairo and Pango.

The bar provides Hyprland workspaces and window title, a clock and calendar,
CPU/memory/disk/GPU/temperature readings, PipeWire/PulseAudio output and
microphone controls, wired network status, media controls, a focus timer,
clipboard history, notification history, a configurable widget menu, and a
StatusNotifierItem tray.

## Prerequisites

Build requirements:

- Linux with a Wayland compositor exposing `zwlr_layer_shell_v1` (Hyprland is
  the intended target and is required for workspaces, window titles, and
  workspace activation).
- Blood `0.0.28`, matching `workspace.blood`.
- Clang 16+ (or the compiler selected by `$BLOOD_CC`) and a working C linker.
- Development/linker packages for `cairo`, `pangocairo-1.0`, `pango-1.0`,
  `gobject-2.0`, `glib-2.0`, `xkbcommon`, `dbus-1`, `gdk_pixbuf-2.0`, and
  `libm`.
- An Iosevka Nerd Font installation for the default theme, or a configured
  font that provides the Nerd Font symbols used by the bar.

Runtime helpers are optional; see [External helpers](#external-helpers). At
minimum, `pactl` provides audio state, and `df` provides disk usage. Missing
sensors, commands, or modules degrade to unavailable readings instead of
stopping the bar.

### Vendored Wayland dependency

`workspace.blood` includes the vendored `wayland` package at
`vendor/libwayland-blood`, pinned at commit
`fdc522fb6d24823b3c74a92adf1cef1a8f31d4e0` from upstream
<https://github.com/spinualexandru/libwayland-blood>. It is a Blood port of
libwayland and supplies the client API, cursor support, and native C helpers.
The snapshot is vendored as ordinary source files (no submodule or separate
checkout is required); see [`vendor/README.md`](vendor/README.md). The generated
client bindings in `app/src/xdg.blood` and `app/src/layer_shell.blood` were
produced from the protocol XML files in `protocol/`. No system installation is
performed.

## Build

From the repository root:

```sh
mkdir -p build
blood build bloodbar.main -o build/bloodbar
```

The output directory is not created automatically. For a quick smoke check
without a Wayland session:

```sh
./build/bloodbar --version
./build/bloodbar --help
```

## Run and autostart

Start the bar inside a Wayland session:

```sh
./build/bloodbar
./build/bloodbar --config examples/themes/midnight.json
```

The bar reads the default config path automatically; `--config PATH` overrides
it. `--socket PATH` and `--ipc-socket PATH` override the IPC socket path.
`--version` prints the bar version and `--help` prints usage.

For a portable per-user installation and Hyprland autostart:

```sh
mkdir -p "$HOME/.local/bin"
install -m 0755 build/bloodbar "$HOME/.local/bin/bloodbar"
```

In `hyprland.conf`:

```ini
exec-once = sh -c 'exec "$HOME/.local/bin/bloodbar"'
```

For a Hyprland Lua configuration:

```lua
hl.exec_cmd("sh -c 'exec \"$HOME/.local/bin/bloodbar\"'")
```

Reload or restart Hyprland after adding the line. If another top bar is already
running, stop it or expect both bars to occupy the top edge.

## Configuration

Configuration is JSON. It is read from the first available source:

1. `--config PATH`
2. `$BLOODBAR_CONFIG`
3. `$XDG_CONFIG_HOME/bloodbar/config.json`
4. `$HOME/.config/bloodbar/config.json`

A missing file uses built-in defaults. Every key is optional, and edits are
picked up live without restarting (checked every `reloadMs`, minimum 50 ms).
Removing a key restores its default on the next successful reload. Invalid
JSON, colors, layouts or menu entries leave the last good configuration in
place. Bloodbar reports the error once and waits for another edit.

Start from [`config.example.json`](config.example.json):

```sh
mkdir -p "$HOME/.config/bloodbar"
cp config.example.json "$HOME/.config/bloodbar/config.json"
```

Default values live in `app/src/api.blood` (`theme.default()`):

| Key | Default |
| --- | --- |
| `font` | `Iosevka Nerd Font Mono` |
| `symbolFont` | `Iosevka Nerd Font` |
| `fontSize` | `14` |
| `height` | `34` |
| `margin` | `10` |
| `background` / `popup` | `#262427` at alpha `0.9` / `0.98` |
| `border` | `#545452` at alpha `0.6` |
| `text` / `bright` / `secondary` / `dim` | `#fcfcfa` at alpha `0.75` / `0.9` / `0.6` / `0.4` |
| `hover` / `selected` / `attention` | `#545452` at alpha `0.3` / `0.45` / `0.6` |
| `reloadMs` | `500` |
| `ipcSocket` | `$XDG_RUNTIME_DIR/bloodbar.sock` |

Colors may be hex (`#rgb`, `#rgba`, `#rrggbb`, `#rrggbbaa`), an
`[r, g, b, alpha]` array (RGB in `0..255` or `0..1`, alpha in `0..1`), or an
object `{"r": ..., "g": ..., "b": ..., "a": ...}`. A `theme` object wrapper and
top-level color keys are also accepted. `reloadMs` is clamped to at least 50.
`ipcSocket` can be overridden by `--socket`/`--ipc-socket` or `$BLOODBAR_IPC`.
A CLI or environment socket override stays fixed across live reloads.

### Themes

Six ready-made themes are in [`examples/themes`](examples/themes/README.md):

| Theme | Palette | Height | Margin |
| --- | --- | ---: | ---: |
| [Midnight](examples/themes/midnight.json) | Deep navy and cyan | 34 px | 10 px |
| [Ember](examples/themes/ember.json) | Warm charcoal and amber | 32 px | 6 px |
| [Graphite](examples/themes/graphite.json) | Edge-to-edge monochrome | 28 px | 0 px |
| [Linen](examples/themes/linen.json) | Ivory, espresso and rust | 36 px | 12 px |
| [Glacier](examples/themes/glacier.json) | Ice blue, ink and cobalt | 32 px | 4 px |
| [Orchid](examples/themes/orchid.json) | Aubergine and lilac | 38 px | 12 px |

```sh
./build/bloodbar --config examples/themes/linen.json
```

To switch themes live from the repository root, run the bar against a working
copy and replace it without editing the examples:

```sh
mkdir -p build
cp examples/themes/midnight.json build/preview.json
./build/bloodbar --config build/preview.json
# in another terminal:
cp examples/themes/orchid.json build/preview.json
```

### Layout and widget menu

Add `layout` and `widgetMenu` at the top level of any theme JSON file. Both
are optional, apply to all monitors, and reload when saved. See the
[`minimal`](examples/layouts/minimal.json) and
[`rearranged`](examples/layouts/rearranged.json) examples.

```json
{
  "layout": {
    "left": ["workspaces", "title"],
    "center": ["media", "clock"],
    "right": ["cpu", "memory", "divider", "audio", "network", "widgets", "tray"]
  },
  "widgetMenu": ["Focus timer", "Media", "Hardware", "Notifications"]
}
```

Each section (`left`, `center`, `right`) is read left to right, including
`right`. Move a name between arrays to move its button, remove a name to hide
it, and omit a section to leave that section empty. Remove the entire `layout`
key to restore the automatic responsive layout.

| Bar module | What appears |
| --- | --- |
| `workspaces`, `title`, `clock` | Workspace buttons, window title, date and time |
| `cpu`, `memory`, `disk`, `summary` | Individual readings or a compact summary |
| `timer`, `media`, `microphone` | Running countdown, available player and microphone controls |
| `audio`, `network`, `tray` | Output volume, network status and visible tray items |
| `widgets` | Button that opens the widget menu |
| `divider` | Vertical separator, repeatable |

Module names are case-sensitive. Each module other than `divider` may appear
at most once across all three sections.

`widgetMenu` accepts each page name once, in any order: `Hardware`, `Network`,
`Media`, `Focus timer`, `Microphone`, `Clipboard`, and `Notifications`. Omit
`widgetMenu` for the full menu in default order; use `[]` for an empty menu.
Unknown or duplicate entries invalidate the edit and keep the previous
configuration.

Layout and menu settings control visibility only. Direct shortcuts and IPC can
still open pages omitted from the menu. Hiding Clipboard does not stop history
collection; use Pause on the Clipboard page to stop it.

## IPC

The bar listens on a local Unix socket. Socket path precedence is:
`--socket` / `--ipc-socket`, `$BLOODBAR_IPC`, JSON `ipcSocket`, then
`${XDG_RUNTIME_DIR}/bloodbar.sock` (falling back to `/tmp/bloodbar.sock` when
`XDG_RUNTIME_DIR` is unset). The socket is created with mode `0600` and only
accepts connections from the same user. Commands target the focused monitor,
falling back to the first monitor.

```sh
./build/bloodbar ipc call bar toggleCalendar
./build/bloodbar ipc call bar toggleAudio
./build/bloodbar ipc call bar widgets "Focus timer"
./build/bloodbar ipc call bar widgets ""
./build/bloodbar ipc --socket "$XDG_RUNTIME_DIR/bloodbar.sock" call bar widgets "Media"
```

`widgets` with no page or an empty page opens the widget menu. Page names are
`Hardware`, `Network`, `Media`, `Focus timer`, `Microphone`, `Clipboard`, and
`Notifications`. Successful commands print `ok` and exit 0; unreachable
sockets or invalid usage exit non-zero. `--config PATH` is accepted by the IPC
client to locate `ipcSocket`; `--path DIR` is accepted and ignored for
compatibility with older command lines.

## Controls

| Area | Controls / behavior |
| --- | --- |
| Workspaces | Click to activate. Shows only this monitor's workspaces sorted by ID. The active workspace is underlined, brighter on the focused monitor; urgent workspaces get a stronger background. |
| Window title | Shows this monitor's active workspace's last focused window. Long titles truncate; hover for the full title. |
| Clock | Click for the calendar, Monday first, today highlighted. Scroll over the grid or use the arrow buttons to change months. Click the month heading or press Home to return to today. Hover a date for its ISO week; click a date to copy `YYYY-MM-DD`. Right-click the clock to open a terminal year view (`cal -y`). Escape closes the popup. |
| CPU / memory / disk | Stable percentage widths; hover for details. CPU/memory click opens `htop` in the terminal; right-click opens the Hardware page. Disk click opens `df -h /` in the terminal. Readings at 90% or above use the stronger background. |
| Audio | Click to mute/unmute, scroll ±5% (clamped 0–100%). Right-click for the volume slider and output device list. |
| Microphone | Click to mute/unmute; right-click for the Microphone page. `REC` marks an active unmuted default source. |
| Media | Click the bar play/pause icon to open the Media page; right-click toggles playback. |
| Focus timer | Click the countdown to open the Focus timer page. |
| Network | Click to open `nm-connection-editor`; right-click for the Network traffic page. Hover shows interface and addresses. Reports wired link/address state, not Internet reachability. |
| Widgets button | Opens the configured widget menu. Back returns to the menu; Escape closes. |
| Tray | Left-click activates, right-click opens the menu, middle-click sends secondary activation, scroll is forwarded. Passive items are hidden; attention items are highlighted. |
| Divider | Non-interactive vertical separator. |

Terminal actions use `$TERMINAL` or fall back to `ghostty`. Set it to one
executable name or path that accepts `-e`, without arguments or shell syntax.

Popups open below their bar button. With layer-shell v4 or newer, keyboard
focus is on demand. Click inside the popup to focus it if needed. A focused
popup closes when it loses keyboard focus or you press Escape. Older protocol
versions use exclusive keyboard focus while the popup is open. You can also
toggle a popup with IPC. Hovering a bar item shows its tooltip after 500 ms.

### Widget pages

| Widget | Controls |
| --- | --- |
| Hardware | Last 60 seconds of CPU, GPU, and memory usage plus current temperatures. Missing sensors show no reading. |
| Network | Download and upload graphs for the selected wired interface, interface addresses, and an `nm-connection-editor` button. Graph scales are independent. |
| Media | Current player metadata, play/pause, previous/next, and a seek slider when the player supports seeking. |
| Focus timer | Start, pause, or reset a 25-minute focus session or 5-minute break; completion sends a notification and prepares the next interval. The countdown resets when the bar restarts. |
| Microphone | Mute/unmute and device details. |
| Clipboard | Type to filter; click a result or press Enter to copy the first match. Pause/resume collection or clear history. |
| Notifications | Dunst history and a global Do Not Disturb toggle. |

## Privacy and clipboard history

The clipboard watcher starts with the bar and keeps up to 30 distinct,
non-whitespace text items of at most 16 KiB each in memory. It uses
`wl-paste --type text --watch` plus a small `python3` filter invoked through
`sh`, and ignores events unless `CLIPBOARD_STATE=data` (so selections marked
`sensitive` by the source application, as well as `clear`/`nil` events, are
skipped).

Important limits:

- Apps may copy secrets without marking them sensitive. Pause the Clipboard
  page before copying private data.
- Starting or resuming the watcher can include the current clipboard
  selection, and collection is enabled at startup.
- History is memory-only. Clear removes the list and pending stream data but
  leaves the system clipboard intact. History is not securely wiped from
  process memory on clear or pause, and restarting the bar clears it.
- Pausing stops the watcher; hiding the Clipboard page or omitting it from the
  widget menu does not. Use Pause to stop collection.
- Tests never read clipboard contents or write to the system clipboard.

The bar reads local system files under `/proc` and `/sys`, talks to the
Hyprland command/event sockets, the session D-Bus for StatusNotifierItem, and
local PipeWire/PulseAudio state through `pactl`. It does not make network
connections and has no telemetry. IPC is restricted to the current user on a
`0600` socket.

## External helpers

These commands are invoked when the corresponding feature is used. Missing
helpers disable or degrade that feature only.

| Helper | Used for | If unavailable |
| --- | --- | --- |
| `pactl` | Audio state and output/microphone controls | Audio and microphone controls show unavailable |
| `df` | Root filesystem usage | Disk reading shows `—` |
| `ip` | Wired interface addresses | Network state shows `unknown` when linked |
| `playerctl` | Media metadata and playback/seek actions | Media indicator disappears; Media page reports no active player |
| `busctl` | MPRIS capability query | Falls back to default capability assumptions |
| `dunstctl` | Notification history and Do Not Disturb | Notifications page reports failure |
| `notify-send` | Focus timer completion notifications | Notifications are silently skipped |
| `wl-copy` | Copying a calendar date or clipboard item | Copy action is silently skipped |
| `wl-paste`, `python3`, `sh` | Clipboard history watcher | Watcher fails; Pause/Clear still work |
| `nm-connection-editor` | Network click and Network page button | Action is silently skipped |
| `$TERMINAL` (defaults to `ghostty`), `htop`, `cal`, `sh` | CPU/memory `htop`, disk `df`, and clock year view | Action is silently skipped |

## Checks and tests

The clipboard filter tests require `python3` and use synthetic text. Run the
following commands from the repository root.

```sh
mkdir -p build
blood check app
blood test app
blood build bloodbar.main -o build/bloodbar
```

The test suite covers config parsing/live reload, layout geometry and
widget-menu examples, IPC parsing and socket safety, system/audio/media data
parsers, tray/DBusMenu parsing and icon lookup, widget/clipboard/timer logic,
calendar math, and theme examples. Tests do not read clipboard contents or
trigger desktop actions. Live behavior depends on the compositor and installed
helpers and is not exercised by the automated tests.

## Source map

| Path | Role |
| --- | --- |
| `app/src/api.blood` | Shared colors, rectangles, events, actions, `Theme` |
| `app/src/ui.blood` | Cairo/Pango drawing primitives |
| `app/src/platform.blood` | Wayland display, SHM, layer-shell, input/xkb, buffers |
| `app/src/config.blood` | JSON config parsing and live reload |
| `app/src/ipc.blood` | Unix-socket server and CLI client |
| `app/src/layout.blood` | Responsive layout, drawing, hit testing, tooltips |
| `app/src/calendar.blood` | Clock text and calendar popup |
| `app/src/main.blood` | Event loop, actions, popups, integration |
| `app/src/data.blood` | System, audio, Hyprland, and MPRIS data |
| `app/src/widgets.blood` | Focus timer, clipboard, media, notifications, widget pages |
| `app/src/tray.blood` | StatusNotifierItem host, DBusMenu, tray icons |
| `app/src/*_tests.blood` | Offline module tests |
| `app/src/layer_shell.blood`, `app/src/xdg.blood` | Generated protocol client bindings |
| `protocol/` | Input Wayland protocol XML files |
| `vendor/libwayland-blood/` | Vendored Blood libwayland port at the pinned commit |
| `examples/` | Theme and layout examples |
| `API.md`, `DATA.md`, `WIDGETS.md`, `TRAY.md` | Module and integration reference |
| `THIRD_PARTY_NOTICES.md` | Third-party attribution and license pointers |

## Limitations

- **Hyprland integration:** Workspaces, window title, and workspace activation
  depend on Hyprland's command and event sockets and `HYPRLAND_INSTANCE_SIGNATURE`.
  Other layer-shell compositors may show the bar without those modules. Monitor
  matching for workspaces and window titles uses the compositor's
  `wl_output.name` (wl_output version 4+); on older `wl_output` versions the bar
  falls back to stable per-monitor identities (`output-<registry-id>`) so bars
  and popups stay interactive, but Hyprland workspace and title data cannot be
  matched to those outputs and those modules may remain empty. Focus memory and
  urgent state are in memory only and reset on restart.
- **Network:** Only a wired interface under `/sys/class/net` is selected
  (preferring a connected one); Wi-Fi is ignored. Traffic rates are sampled
  every 2 seconds. Link/address state is not a reachability test.
- **Sensors:** CPU/GPU/memory graphs use 30 samples at 2-second intervals.
  Temperatures come from known `hwmon` names (`k10temp`/`coretemp` as CPU,
  `amdgpu` as GPU, `nvme` as SSD); other sensors are ignored. GPU utilization
  reads `gpu_busy_percent` when exposed by the driver.
- **Audio:** Only the default output sink and default source are controlled,
  through `pactl` JSON output (PipeWire Pulse or PulseAudio). External changes
  refresh every 2 seconds; local actions update optimistically and reconcile
  on the next refresh. There is no per-application mixer.
- **Media:** Metadata is polled through `playerctl` every 1 second (600 ms
  while the Media page is open, 2 seconds when idle); MPRIS capabilities are
  refreshed through `busctl` every 5 seconds. External changes can lag, and
  seek/previous/next depend on the player's MPRIS implementation.
- **Notifications:** Dunst history and Do Not Disturb are polled through
  `dunstctl` only while the Notifications page is open (every 5 seconds).
- **Tray:** The tray provides a StatusNotifierItem watcher if no other watcher
  exists and otherwise registers as a host. DBusMenu accelerator shortcuts are
  not drawn, menu events use timestamp 0, and opening a menu performs a short
  synchronous D-Bus fetch. Overlay icons and `XAyatanaSecondaryActivate` are
  not implemented. Icon-name lookup scans a curated theme list rather than
  full `index.theme` inheritance.
- **Clipboard and notifications:** History is memory-only and not securely
  wiped. Focus timer state resets on restart. Requires `wl-paste` and
  `python3`; clipboard capture uses `sh` and standard shell utilities.
- **Layout:** One layout applies to all monitors. In the automatic layout the
  clock stays centered, titles yield space first, system stats collapse to a
  summary below 1200 px and disappear below 900 px, where audio, network, and
  tray remain. Custom layouts accept only the documented module and page
  names; one invalid value rejects the whole reload. Modules with no current
  content (for example timer when stopped, media with no player, or an empty
  tray) are not drawn.

## License and attribution

Bloodbar is available under the [MIT License](LICENSE). The vendored Wayland
port and generated protocol bindings retain their upstream licenses.
See the [third-party notices](THIRD_PARTY_NOTICES.md) and
[libwayland-blood license](vendor/libwayland-blood/LICENSE).
