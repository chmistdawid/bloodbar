# Widgets (`app/src/widgets.blood`)

Implements the widget state, focus timer, clipboard history, media polling,
notification history, microphone state sync, the seven widget pages, and the
configurable widget menu. `calendar.blood` owns the calendar popup and
`data.blood` owns the audio popup. The public contract is in
[`API.md`](API.md); tests are in `app/src/widgets_tests.blood`.

## Capabilities and wiring

- Pure functions (no extra capabilities): `widgets.init`, `widgets.duration`,
  `widgets.countdown`, `widgets.timer_running`, `widgets.toggle_timer`,
  `widgets.reset_timer`, `widgets.toggle_capture`, `widgets.clear_clips`,
  `widgets.set_menu`, `widgets.summary`, `widgets.popup_height`,
  `widgets.popup_event`, `widgets.sync_data`, `widgets.player_action_args`.
- `widgets.draw_popup` needs `UiC`.
- `widgets.tick` needs `std.sys.Process` (from `std.sys.Host` in `main`). The
  clipboard child handle is stored in a `std.hot` box so `WidgetsState` stays
  non-linear.

Integration in `main`:

1. Create `w = widgets.init(now_ms)` once and apply the configured menu with
   `widgets.set_menu(mut w, cfg.widget_menu)` at startup and on config reload.
2. Each loop tick: `widgets.sync_data(mut w, app.data)` and then
   `widgets.tick(mut w, now_ms)`. `data.audio` is authoritative for microphone
   state; a popup mute click holds an optimistic state for 2 s (a wall-clock
   deadline, not a tick count) while `pactl` and the next sample reconcile.
3. `w.popup_page` is the active page string: `""` is the menu, otherwise one of
   `Hardware`, `Network`, `Media`, `Focus timer`, `Microphone`, `Clipboard`,
   `Notifications`. Main sets it when opening a page; `popup_event` updates it
   on menu/Back/Escape transitions.
4. Popup size is `350 x widgets.popup_height(w, d, w.popup_page)`.
   `draw_popup` draws the background, 1 px border, header, content, and bottom
   padding for the popup rect (normally `Rect { 0, 0, 350, height }`). Event
   coordinates are relative to that rect and `popup_event` returns `true` when
   main should close the popup.
5. `widgets.tick` refreshes `w.player` itself (playerctl metadata, local
   position interpolation, MPRIS capabilities). Do not also drive
   `w.player` from `data.media_*`.

## Menu and popup layout

Configured page order lives in `w.menu_pages`. `widgets.set_menu(mut w, None)`
restores the full default order; `Some([])` produces an empty menu; otherwise
the given list is used exactly. Invalid page names/duplicates are rejected by
`config.parse` before reaching widgets. Back from a page returns to the
configured menu; direct page entry (for example IPC) still works when a page is
omitted from the menu.

Geometry constants: outer width 350; content x 14, width 322; header
`‹ Back` at (14, 14, 70x26), close `×` at (306, 14, 30x26), divider at y=53,
content starts at y=65. Menu rows start at y=65, height 34 px; menu height is
`79 + len(menu_pages) * 34`. Entry heights for pages are computed by
`popup_height` from the page content.

Input handling:

- Mouse hover highlights; press handles menu/Back/close, Network
  `Edit connections` (sets `nm-connection-editor` and closes), timer
  Start/Pause/Reset/interval, microphone mute toggle, media buttons and seek
  slider drag, clipboard search/list click copy and close, Pause/Resume, Clear,
  notification DND toggle and scroll, and list scrolling.
- Keyboard: Escape closes the popup and clears the page; Back returns to the
  configured menu. Menu Up/Down moves selection and Return opens the page;
  Clipboard accepts text search input, Backspace on a UTF-8 boundary, Up/Down
  scroll, and Return copies the first match and closes. Media actions use
  buttons only.

## Pages and behavior

- **Hardware:** CPU, GPU, and memory 60-second graphs from `d.samples` with a
  0..100 ceiling, plus sorted temperature labels in two columns. Missing
  readings show no value.
- **Network:** Download and upload graphs for the selected interface with
  independent scales (minimum 1024 B/s), addresses, and an
  `nm-connection-editor` button.
- **Media:** Current player metadata, play/pause, previous/next, and a seek
  slider when `length_ms > 0` and `can_seek`. Metadata is polled with
  `playerctl -s --all-players metadata --format ...{{playerName}}\t{{playerInstance}}`
  every 1 s (600 ms while this page is open, 2 s when no player exists), choosing
  the playing player else the first. `playerInstance` is the control target,
  falling back to `playerName` only when the metadata field is empty. Position
  interpolates between samples; capabilities refresh from one
  `busctl --user --json=short call org.mpris.MediaPlayer2.<player_instance> ...
  Properties.GetAll` every 5 s. `CanPlay` and `CanPause` are retained separately,
  along with the other capabilities, for the same player across metadata
  refreshes (reset when the player instance changes); the play/pause toggle is
  recomputed for the current state, requiring `CanPlay` while paused and
  `CanPause` while playing (including after the optimistic click). Previous,
  play-pause, next, and seek build their argv through the shared
  `widgets.player_action_args` helper; both popup buttons and the bar's
  `HIT_MEDIA` right-click use it with the selected player's
  `playerInstance`, avoiding a generic `playerName` fallback. Commands run
  `playerctl -p <player_instance> ...` only when the corresponding capability
  allows, and selection and position are frozen while dragging the seek slider;
  `Leave` cancels an in-progress drag. Play/pause/seek refresh holds use
  wall-clock deadlines (400 ms and 800 ms) rather than iteration counts.
- **Focus timer:** 25-minute focus and 5-minute break intervals with a
  wall-clock deadline and ceiling countdown. Start/pause toggles the timer;
  Reset restarts the current interval; the interval button switches focus/break.
  Completion spawns a detached `notify-send "Focus timer" <message>` with null
  stdio so a slow or missing notifier cannot block the event loop, then arms the
  opposite interval. State resets on bar restart.
- **Microphone:** Shows device description and state, with a mute/unmute button
  that optimistically toggles and runs
  `pactl set-source-mute @DEFAULT_SOURCE@ toggle`.
- **Clipboard:** Search box filters case-insensitively; clicking a row copies
  it via `wl-copy` and closes; Return copies the first match. Pause/Resume
  controls capture; Clear removes history without touching the system
  clipboard.
- **Notifications:** Dunst history and Do Not Disturb toggle via `dunstctl`.
  History and `is-paused` are polled on entering the page and every 5 s while
  it remains open. Parse/command failure sets `notifications_failed`; DND click
  runs `dunstctl set-paused toggle` and refreshes shortly after.

## Clipboard watcher

The watcher is enabled at startup (`capture = true`). It spawns one tracked
process group through `sh` that runs

```sh
wl-paste --type text --watch python3 -u -c <filter>
```

The filter accepts only events where `CLIPBOARD_STATE` is explicitly `data`;
missing, `sensitive`, `nil`, `clear`, and other states are ignored,
reads at most 16385 bytes from stdin, rejects text longer than 16384 bytes or
whitespace-only content, and writes one JSON-encoded line per accepted item to
stdout. A shell wrapper holds the parent's stdin pipe with a blocking `cat` EOF
guard so the child chain exits if the bar dies; there is no spool file, no
runtime data file, and no polling loop.

The parent reads stdout non-blockingly each tick, frames partial lines in
memory with size limits, and keeps at most 30 distinct newest-first items of at
most 16 KiB each. Pause aborts the tracked process group, clears pending data,
and stops spawning; resume starts a new watcher (which may include the current
selection). Clear drops history and pending data and discards any in-flight
output; the system clipboard is untouched. Watcher exit or errors set
`watcher_failed`, visible on the Clipboard page.

Privacy limits: apps can put secrets on the clipboard without marking them
sensitive; pause before copying private data. History is memory-only, is not
securely wiped on clear/pause, and disappears on restart. Automated tests use
synthetic strings and never read the real clipboard.

## Tests and known limits

`app/src/widgets_tests.blood` covers timer formatting/state, clipboard bounds,
distinctness, filtering/search editing/scroll clamping, streamed JSON frame
ingestion, watcher privacy/parent-death guards, the actual Python filter on
synthetic missing/`sensitive`/`nil`/`clear`/`data` states and size bounds, menu
subset/order/empty cases, text wrapping, formatting, notification parsing,
playerctl/MPRIS parsing (including `playerInstance` fallback, realistic busctl
JSON, same-name browser instances targeting the exact instance, asymmetric
`CanPlay`/`CanPause` capabilities and toggle recomputation, capability retention
across same-player refreshes, shared `-p` action/seek args, elapsed media/mic
hold deadlines, drag selection stability and `Leave` cancellation), timer
notification argv, and popup heights. The filter tests spawn
only a local `python3` child with synthetic environment/stdin; tests never invoke
`wl-paste` or touch the real clipboard, media, or desktop state.

Known limits:

- Notification history parsing tolerates the `dunstctl` shape
  `{"data":[[{"appname":...,"summary":...,"body":...}]]}`; malformed fields
  become empty strings.
- Media capability refresh keeps defaults if `busctl` or its JSON is
  unavailable; same-player metadata refreshes preserve the last known
  `CanPlay`/`CanPause` and other capabilities while recomputing the toggle for
  the current playback state, capabilities reset when the player instance
  changes, and no capability verification happens without a player. Timer completion
  notifications are fire-and-forget detached spawns, so delivery failures are
  silent and the detached notifier is not reaped by the bar.
- Clipboard history is not securely wiped from heap memory; parent death relies
  on the stdin pipe EOF guard rather than a Linux `pdeathsig` call.
- No cursor-shape changes (Cairo drawing only) and no horizontal scrolling.
- No notification click actions; the Notifications page only displays history
  and toggles DND.
