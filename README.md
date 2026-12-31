# NRG Engine (iOS)

Godot-based game engine editor for iPhone and iPad, built from the real
Godot Engine source (MIT) with NRG iOS patches. The editor UI is Godot's
own editor (Scene Tree, Inspector, FileSystem, GDScript editor, 2D/3D
viewport, Animation, TileMap, shader editor), not a lookalike.

Developer by NGI Studio. Bundle ID `com.nrg.engine`, landscape,
iPhone + iPad.

## How it works

This repo is small on purpose. It does not contain the Godot source;
the GitHub Actions workflow clones Godot **4.7.2-stable** pinned at
commit `ed1daf0bf001b61586d9930840f2f1394092c079`, applies the patches
in `patches/`, builds the iOS editor on a macOS runner, and packages
an unsigned IPA artifact (`NRG-Engine-unsigned-IPA`) for sideloading
with ESign/GBox.

Build command (in CI):

```sh
scons platform=ios target=editor arch=arm64 optimize=size \
  debug_symbols=no lto=none vulkan=no metal=yes opengl3=yes \
  accesskit=no module_text_server_fb_enabled=yes \
  cache_path=.scons_cache -j$(sysctl -n hw.ncpu)
```

That produces `bin/libgodot.ios.editor.arm64.a`, a static library
containing the SwiftUI `@main` app. `scripts/package_ipa.sh` links it
with the iOS frameworks (`-force_load`, so the editor is not dropped
as dead code), adds `wrapper/Info.plist` (display name NRG Engine,
`godot_cmdline=[--project-manager]`, landscape only, Files sharing),
icons and the launch storyboard, and zips `Payload/NRG Engine.app`
into `NRG-Engine-unsigned.ipa`.

## Patches

- `0001-single-process-relaunch.patch` — iOS cannot spawn a second
  Godot process, so `create_instance()` records the arguments and the
  renderer loop tears down and re-setups Main in-process. This covers
  Project Manager → Editor, Editor → Project Manager, restart, and
  Play (editor tears down, game runs, Stop overlay / game quit brings
  the editor back). Debugger arguments are stripped for Play;
  `execute`/`create_process` report unavailable instead of forking.
- `0002-ios-sandbox-paths.patch` — editor data/config go to
  `Library/Application Support` (not `.`), Documents is the system
  documents dir, and the default project path is `Documents/Projects`
  (visible in the Files app).
- `0003-touch-right-click-keyboard-accessory.patch` — long-press and
  two-finger tap synthesize a right click for editor context menus;
  the virtual keyboard gains a code accessory row
  (Tab/Esc/arrows/brackets/symbols). Touch-to-mouse emulation is
  already Godot's default.

## v1 limits (honest)

- First build includes everything above; expect device-test fixes
  step by step afterwards. A green CI build does not prove it runs.
- Play reloads the editor afterwards (single-process teardown), so
  there is no live debugger, no breakpoints, no remote scene tree
  during Play. Unsaved editor state should be saved before Play.
- GDScript only. No C#/.NET, no dynamically loaded third-party
  GDExtensions, no one-click deploy or external editor (iOS cannot
  spawn them; those actions fail with an error instead of crashing).
- No in-app standalone export. IPA/Android export of games is planned
  later via GitHub Actions.
- Renderer: Metal (Mobile) with OpenGL3 Compatibility fallback;
  no Vulkan/MoltenVK in v1.
- Projects are created/opened from `Documents/Projects` or anywhere
  the Files app exposes; import via the Files app.

## License

Godot Engine is MIT licensed; see `LICENSE` and `NOTICE`. NRG Engine
is independently built from Godot and is not an official Godot
Foundation product.
