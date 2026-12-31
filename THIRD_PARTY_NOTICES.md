# Third-party notices

Bloodbar is distributed under the [MIT License](LICENSE). The following
third-party components retain their own copyright and license notices.

## libwayland-blood (vendored)

- Location: [`vendor/libwayland-blood`](vendor/libwayland-blood)
- Upstream: <https://github.com/spinualexandru/libwayland-blood>
- Pinned commit: `fdc522fb6d24823b3c74a92adf1cef1a8f31d4e0`
- Description: Blood port of libwayland (client, server, cursor, EGL, and
  protocol support) based on libwayland 1.26.90.
- License: MIT-style license, with the original libwayland copyright notices;
  see [`vendor/libwayland-blood/LICENSE`](vendor/libwayland-blood/LICENSE) for
  the complete notice.

The vendored snapshot contains the upstream package manifest, Blood sources and
tests, native support files, C headers, and the license file; demo
applications, media, scanner, and standalone build tooling are omitted.

## Generated Wayland protocol bindings

`app/src/layer_shell.blood` and `app/src/xdg.blood` are generated client
bindings for the protocol files in `protocol/`. The copyright and permission
notices are preserved in those source files and in the protocol XML files:

- `protocol/wlr-layer-shell-unstable-v1.xml` / `app/src/layer_shell.blood`:
  Copyright © 2017 Drew DeVault. Permission to use, copy, modify, distribute,
  and sell this software and its documentation for any purpose is granted
  without fee, subject to retaining the copyright and permission notice.
- `protocol/xdg-shell.xml` / `app/src/xdg.blood`: Copyright © 2008-2013
  Kristian Høgsberg, Copyright © 2013 Rafael Antognolli, Copyright © 2013
  Jasper St. Pierre, Copyright © 2010-2013 Intel Corporation, Copyright ©
  2015-2017 Samsung Electronics Co., Ltd, Copyright © 2015-2017 Red Hat Inc.
  Permission is granted under the MIT-style terms reproduced in those files.

## Build and runtime libraries

Bloodbar links against system libraries that are not bundled with this
repository: Cairo, Pango/Pangocairo, GLib/GObject, xkbcommon, libdbus, and
gdk-pixbuf. Those libraries remain under their respective licenses and are
provided by the user's distribution.
