# yabUI 1.3.0

- Fixes an empty grid slot caused by a stale Finder tile. The bundled yabai runtime now checks Finder tiles against the system window list when Finder windows open, gain focus, or change title.
- Adds a **Float Window / Tile Window** control to the menu bar pop-up. Click a window to select it. **Option-F** toggles floating for the focused window. If you already use yabUI's managed skhd bindings, apply the updated bindings under **Settings → Keyboard shortcuts**.
- Verifies that Space focus actually changed and tries focusing a window on the target Space when the initial switch fails.
- Adds experimental same-display Space reordering through Mission Control without changing System Integrity Protection. This path requires Accessibility permission for yabUI itself and stops if the Space thumbnails cannot be identified. Cross-display Space moves still require the scripting addition.

macOS may ask you to grant Accessibility permission to the updated **yabUI Runtime** helper after upgrading. This build is ad-hoc signed and is not notarized.
