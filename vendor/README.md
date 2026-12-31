# Vendored dependencies

Bloodbar includes [libwayland-blood](https://github.com/spinualexandru/libwayland-blood/tree/fdc522fb6d24823b3c74a92adf1cef1a8f31d4e0)
at revision `fdc522fb6d24823b3c74a92adf1cef1a8f31d4e0` as ordinary source files.
Building Bloodbar requires no submodule setup or separate Wayland port checkout.

The snapshot includes the upstream package manifest, Blood sources and tests,
native support files, C headers and [license](libwayland-blood/LICENSE).
The demo applications, media, scanner and standalone build tooling are omitted.

## Updating the snapshot

Use a separate upstream checkout and review the new revision. Export into an
empty directory to avoid retaining obsolete files.

```sh
git archive HEAD LICENSE package.blood src native cabi/include | tar -x -C "$destination"
```

Replace the contents of `vendor/libwayland-blood` with that export. Update
the revision link above and review protocol changes against the bindings in
`app/src`. From the Bloodbar project root, run `blood check`, `blood test`
and `blood build bloodbar.main -o build/bloodbar` after creating `build/`.
