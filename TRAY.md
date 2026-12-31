# Tray (`app/src/tray.blood`)

Implements the StatusNotifierItem (SNI) host/watcher, icon loading, and
DBusMenu popup. The public interface is described in [`API.md`](API.md); tests
are in `app/src/tray_tests.blood`.

## Linking and capabilities

`app/package.blood` declares the FFI symbols and links `dbus-1` and
`gdk_pixbuf-2.0`. `tray.blood` exports `shareable extern service TrayC`, which
must be provided by `main.blood` alongside `UiC` (the shared `provide` block
already includes it).

- `tray.init` needs `TrayC`.
- `tray.tick` needs `TrayC`, `std.sys.Env`, and `std.sys.Fs`.
- `tray.click`, `tray.scroll`, and `tray.popup_event` need `TrayC`.
- `tray.draw_item` and `tray.draw_popup` need `UiC`.
- `tray.item_size`, `tray.popup_open`, and `tray.popup_size` need no extra
  capabilities.

No additional threads or child processes are spawned. D-Bus work is pumped
non-blockingly from `tray.tick`, except short menu fetches on user clicks.

## Watcher, host, and item refresh

On `tray.init`, the module connects to the session bus with a private libdbus
connection and subscribes to SNI, watcher, and DBusMenu signals.

- If `org.kde.StatusNotifierWatcher` is free, the module requests the name
  without queueing and becomes the watcher. As watcher it implements
  `RegisterStatusNotifierItem`, `RegisterStatusNotifierHost`,
  `org.freedesktop.DBus.Properties` (`Get`, `GetAll`, `Set` with a read-only
  error), `Introspect`, and `Peer.Ping`; it emits item
  registered/unregistered and host registered signals, and removes items on
  `NameOwnerChanged`.
- If another watcher owns the name, it is left untouched. The module registers
  a host name `org.kde.StatusNotifierHost-<pid>-<monotonic>`, calls
  `RegisterStatusNotifierHost`, reads `RegisteredStatusNotifierItems`, and
  follows watcher registration signals. If the external watcher disappears,
  the module attempts to take over the watcher name while keeping known items.

`RegisterStatusNotifierItem` replies before any property read. Item
registrations are queued and `GetAll` requests are sent asynchronously, matched
by reply serial in the poll loop. Placeholder items start `Passive` until their
first properties arrive; pending requests time out after 2 seconds. `New*`
signals mark an item dirty for one refresh, and `NameOwnerChanged` removes dead
items. Item icons are resolved and loaded on demand.

## Icons

- Uses the attention icon (`Status == NeedsAttention`) when present, otherwise
  the normal icon. `IconPixmap` / `AttentionIconPixmap` ARGB32 big-endian data
  (`a(iiay)`) is converted to straight-alpha RGBA `Image`; among pixmaps, the
  size closest to 24 px wins.
- `IconName` is resolved through `IconThemePath` (colon-separated), then
  `$XDG_DATA_HOME/icons` (default `~/.local/share/icons`), `~/.icons`,
  `$XDG_DATA_DIRS/icons` (default `/usr/local/share:/usr/share`), plus
  `/usr/local/share/icons`, `/usr/share/icons`, and `/usr/share/pixmaps`.
- Lookup checks direct paths and common sizes (`24x24`, `22x22`, `32x32`,
  HiDPI variants, `16x16`, `48x48`, `scalable`, `symbolic`) and categories
  (`apps`, `actions`, `status`, `devices`, `places`, `notifications`) for
  `.png`, `.svg`, or `.xpm` files. Absent theme roots, theme directories,
  size directories, and category directories are skipped before probing
  files. Files are loaded with gdk-pixbuf at 24x24 preserving aspect and
  drawn at 18x18 centered; missing icons draw a dot fallback. Successful
  lookups are cached per item until the name/theme changes; failed lookups
  are negatively cached per item with a coarse 30-second backoff and
  invalidated by `NewIcon`/`NewAttentionIcon`/`NewStatus` signals.

Icons are drawn with `tray.draw_item` at a fixed 30x26 item rect in the bar.
Passive items are skipped by `main`; attention items use the attention styling.

## Menus and activation

Right-click (or left-click on an `ItemIsMenu` item with a menu) fetches
`com.canonical.dbusmenu` using `AboutToShow` and `GetLayout` (depth 1) and opens
the internal popup: 250 px wide, 28 px rows, 9 px separators, 12 px padding.
`GetLayout` replies are parsed in the standard `u(ia{sv}av)` shape (a top-level
revision `u` followed by the layout struct) and in the older wrapped single
struct form. Malformed replies, including bad property, tooltip, and nested
menu node types, are rejected or skipped without aborting.
The popup supports labels, separators, enabled/visible flags, check/radio
toggles, submenus in the same popup with a `← Back` row, keyboard navigation
(Up/Down/Left/Right/Return/Escape), mouse hover/press/scroll, and sends
`Event(id, "clicked", int32 0, 0)`. `LayoutUpdated` refreshes an open menu on a
later tick. Method calls for menus happen on demand from `tray.click` or
`tray.popup_event`, not from `tray.tick`; `AboutToShow` uses a 250 ms timeout
and `GetLayout` 450 ms.

Activation mapping:

- Left click: `Activate(0, 0)` (or opens the menu for `ItemIsMenu` items).
- Middle click: `SecondaryActivate(0, 0)`.
- Right click: menu popup; no-op with no menu.
- Scroll: `Scroll(120, "vertical")` for positive delta and `-120` for negative.

Void SNI/DBusMenu calls set `no_reply` and do not wait. `click` and
`popup_event` return `true` only when the internal menu popup opened or should
close. The `actions` parameter is accepted for API compatibility and unused.

## Tests and limitations

`app/src/tray_tests.blood` contains unit tests for status mapping, label
cleaning, registration parsing, ARGB-to-RGBA conversion, image cloning, icon
search lists, symbol widths, `IconThemePath` lookup, negative icon cache
backoff, standard/wrapped/malformed in-memory libdbus `GetLayout` replies, and
malformed `ToolTip` structure rejection. They start no bus or watcher; libdbus
replies used by parser tests are constructed in memory only.

Current limitations:

- Icon lookup scans a curated theme list and common sizes/categories rather
  than parsing `index.theme` inheritance; `IconThemePath` is searched first.
- DBusMenu shortcuts/accelerators are not drawn, menu event timestamps are 0,
  and `AboutToShow`/menu layout are fetched synchronously on user click.
- Overlay icons and `XAyatanaSecondaryActivate` are not used; middle click sends
  standard `SecondaryActivate`.
- An item that never answers `GetAll` stays a `Passive` placeholder after the
  2-second timeout until another SNI signal triggers a refresh.
- Missing icons are not retried on every refresh; the negative cache retries
  after roughly 30 seconds or when an icon/status signal invalidates it.
- Menu labels strip `_` mnemonic markers.
- Home/End keys are not handled in menus; keyboard support covers arrows,
  Return, and Escape.
