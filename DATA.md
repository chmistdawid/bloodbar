# System data and audio (`app/src/data.blood`)

Implements the `SystemData` / `AudioState` contract in [`API.md`](API.md),
the audio output popup, Hyprland state from the event/command sockets, and an
optional standalone MPRIS helper API. Tests are in `app/src/data_tests.blood`.

## Sampling and sources

`data.init(now_ms)` performs the initial reads and `data.tick(mut d, now_ms)`
is called from the main loop. All expensive refreshes are throttled internally
and `SystemData.changed` is set only when visible state changes.

| Data | Source | Refresh |
| --- | --- | --- |
| CPU | `/proc/stat` (guest fields excluded) | 2 s; first sample ~250 ms after init |
| Memory | `/proc/meminfo` (reclaimable cache excluded) | 2 s |
| Disk | `df -P -B1 /` | 2 s |
| Temperatures / GPU | `/sys/class/hwmon`, `/sys/class/drm/*/device/gpu_busy_percent` | 2 s |
| Network interface / addresses / traffic | `/sys/class/net`, `ip -j address show dev <iface>`, sysfs counters | addresses every 5 s, traffic every 2 s |
| Audio | `pactl -f json info` and one `pactl -f json list` | every 2 s |
| Hyprland | `$XDG_RUNTIME_DIR/hypr/$HYPRLAND_INSTANCE_SIGNATURE/.socket.sock` and `.socket2.sock` | events + fallback refresh |

`last_sample_ms` and `available = true` advance only when a sample tick reads
at least one actual source (CPU, memory, disk, hardware sensor, or traffic
counters); failed sample ticks leave the timestamp untouched. Readings older
than 10 s set `available = false`; the layout then shows `—` or unavailable
text instead of stale values. Sample history is capped at 30 entries (about 60
seconds), and failed ticks do not append synthetic all-unavailable samples.

Network selection is wired-only: it inspects `/sys/class/net`, skips wireless
interfaces, prefers `eno1`, then a connected wired interface, then any wired
interface. `net_state` is `connected` (global addresses found), `linked`
(carrier up, no global addresses), `disconnected`, or `unknown` (address query
failed or returned malformed JSON). Addresses come from `ip -j` scope `global`
entries and are formatted as `address/prefix`. Traffic rates are computed from
the elapsed interval and reset to unavailable when counters decrease or the
interface changes.

Temperatures recognize `k10temp`/`coretemp` as `CPU`, `amdgpu` as `GPU`, and
`nvme` as `SSD`, reading `temp1_input` in millidegrees; duplicate labels get a
numeric suffix. GPU load reads the first/maximum available
`gpu_busy_percent` across DRM cards. Missing sensors leave the temperature list
empty and GPU unset.

## Audio

`AudioState` tracks the default sink (`volume` 0..1, `muted`,
`sink_description`, `sinks`), default source (`mic_available`,
`mic_description`, `mic_muted`, `mic_volume`, non-monitor `sources`), and
`recording`, which is true when an uncorked, non-error source-output references
the default source index while the source is unmuted. All operations require
`std.sys.Process` and call `pactl`:

- `data.toggle_mute` / `data.toggle_sink_mute`
- `data.step_volume(±1)` in 5% steps clamped to 0..1 / `data.set_volume`
- `data.set_default_sink` / `data.set_default_source`
- `data.toggle_mic_mute`
- `data.refresh_audio` forces a read-only refresh

Local actions update state optimistically and reconcile on the next 2-second
sample. Audio popup geometry: 330 px wide; header, 208x26 slider at (14, 73),
84-wide mute/value button at x=232, separator at y=111, then 26 px sink rows
with 4 px gaps; descriptions truncate to 32 bytes on a UTF-8 boundary with `…`.
The popup lists only output sinks. `data.audio_popup_event` handles drag/release
volume changes and Escape (returns `true`). A slider drag remembers its starting
volume: Release and pointer Leave finalize the current value, Escape reverts to
the start value, and a failed finalization restores the starting volume locally
and best-effort on the default sink.

## Hyprland state

`data.hypr_init(now_ms)` connects to the Hyprland command/event sockets using
`XDG_RUNTIME_DIR` and `HYPRLAND_INSTANCE_SIGNATURE`. Both command requests and
event connection/reconnect use non-blocking Unix sockets. The four JSON requests
(`j/workspaces`, `j/clients`, `j/monitors`, `j/activewindow`) share one bounded
deadline (250 ms total per refresh/activation) with non-blocking write/read and
poll waits; response bodies are capped at 4 MiB. A failure or timeout returns
no snapshot change and keeps the previous Hyprland snapshot (including
availability and focus memory). Refresh failures enter exponential backoff
(2 s up to 30 s) so a silent socket is not retried on every event/tick; event
reconnects use the same bounded/backed-off connect path.

Event parsing reads `.socket2.sock` non-blocking with a 64 KiB pending-line cap
and recognizes both legacy and `v2` workspace/window events (for example
`workspacev2`, `createworkspacev2`, `destroyworkspacev2`, `moveworkspacev2`,
`movewindowv2`, `windowtitlev2`, and `urgentv2`) by classifying the base event
name after stripping a trailing `v2`. The event socket is also exposed as
`data.hypr_event_fd(h)` so the main loop can poll it with Wayland and IPC.

Workspace `urgent` state is fed by `urgent>>` events (and the JSON `urgent`
field) and cleared when a refresh observes that workspace as focused.
Per-workspace last-focused window addresses are remembered in memory following
active-window changes.
`data.hypr_workspaces_for_monitor` returns non-negative workspace ids sorted
for a monitor; `data.hypr_active_workspace`, `data.hypr_monitor`, and
`data.hypr_title_for_monitor` read per-monitor state.

`data.hypr_activate_workspace` first sends the current Hyprland Lua dispatcher
`dispatch hl.dsp.focus({ workspace = <id> })`. Only an explicit `ok` reply
acknowledges success; errors, empty replies, timeouts, and connection failures
return failure without retrying. Only an explicit unsupported reply
(case-insensitive `invalid dispatcher`, `unknown dispatcher`, `unsupported`,
`unknown request`, `dispatcher not found`, or `no such dispatcher`) triggers
one fallback to the legacy `dispatch workspace <id>` command using the
remaining shared deadline, which also requires an explicit `ok` reply.
Ambiguous or silent replies never trigger the fallback. Urgency is cleared by
the refresh's observed active workspace, not by dispatch acknowledgement alone.
If the sockets or `HYPRLAND_INSTANCE_SIGNATURE` are unavailable, Hyprland state
is marked unavailable and the rest of the bar continues to work.

Required capabilities: `Env`, `Unix`, `Fs`, `Poll`, `Libc`, and `Clock` for
Hyprland; `Fs` and `Process` for system/audio data.

## Optional MPRIS helper API

`data.media_init`, `media_tick`, `media_current`, `media_toggle_playing`,
`media_previous`, `media_next`, and `media_seek` provide a standalone MPRIS
reader/writer using `playerctl -l`, `playerctl metadata/status`, and
`busctl --user --json=short ... Properties.GetAll`, with position interpolated
between samples. The active player is the playing one, otherwise the first.

The default bar UI does not use this helper; `widgets.blood` polls
`playerctl` directly for the Media page. Do not drive both into the same player
state without choosing one owner.

## Tests

`app/src/data_tests.blood` contains pure parser and geometry tests for CPU,
memory, disk, network/IP, traffic rates, audio popup layout and slider
finalize/revert behavior, `pactl` volume parsing, Hyprland urgency/addresses,
v2 event recognition, dispatch command/fallback rules, staleness accounting,
MPRIS metadata/seek formatting, and `busctl` JSON shapes. Socket regression
tests use only temporary Python mock listeners for a silent socket, a successful
reply, an oversized reply, explicit unsupported dispatch fallback, and snapshot
preservation; no test performs audio, workspace, or system control actions.

## Known limits

- System sampling is Linux-specific and reads local `/proc` and `/sys` files.
- Only wired Ethernet is selected; Wi-Fi is not shown.
- Audio uses `pactl` JSON output and controls only default devices; external
  changes can lag by up to 2 seconds.
- Hyprland focus memory and urgency state are in-memory and reset on restart.
- The command socket request deadline is synchronous inside a tick (up to
  250 ms total per refresh), so a completely silent command socket can still
  add that bounded delay once before backoff; it cannot block indefinitely.
- Legacy Hyprland dispatch fallback is deliberately conservative and depends on
  explicit unsupported-reply text; unrecognized error replies do not fall back.
- Oversized or malformed Hyprland replies and partial event lines past 64 KiB
  are discarded without clearing the last good snapshot.
- MPRIS metadata is polled (up to ~1 s lag), and capability/identity queries
  rely on `busctl` and readable D-Bus properties.
