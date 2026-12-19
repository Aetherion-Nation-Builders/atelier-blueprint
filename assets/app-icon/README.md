# App icons

The stable icon is `cadcraft-1024.png`, rendered from `cadcraft.svg` (Atelier Blueprint's own
icon). The packaging scripts derive the other sizes from it:

| File | Where it goes |
|---|---|
| `cadcraft.ico` | `cadcraft.exe` resources and the MSI shortcuts (Windows) |
| `cadcraft.icns` | `Atelier Blueprint.app/Contents/Resources` (macOS) |
| `cadcraft-256.png` | the window and About icon on Linux, and the AppImage/menu entry |
| `hicolor/<size>/apps/ai.storyteller.cadcraft.png` | the freedesktop icon theme, so docks and menus find the app by its id |

## Nightly

The Nightly channel has its own icon, so a nightly window, taskbar button and bundle are not
mistaken for the stable app. It is the same Atelier Blueprint mark — foreground unchanged, no
badge — on a night-blue background (`#1c2b4a` in place of `#141210`), rendered from `cadcraft.svg`:

| File | Where it goes |
|---|---|
| `cadcraft-nightly-1024.png` | the full-bleed 1024 px master |
| `cadcraft-nightly.png` | the Linux nightly tar (`cadcraft-nightly.png` beside the executable) |
| `cadcraft-nightly.ico` | `cadcraft.exe` of a nightly build (`build.rs`) |
| `cadcraft-nightly.icns` | `CADCraft Nightly.app/Contents/Resources` (upstream's Nightly bundle; not built here), `CFBundleIconFile cadcraft-nightly` |

`nightly-provenance.json` records the exact transform (which fill changed, and from which
colour) and each output's SHA-256, so the nightly icon can be regenerated or reviewed against the stable one. Regenerating
either set is a deliberate change: check the result at 16 px before replacing a file.
