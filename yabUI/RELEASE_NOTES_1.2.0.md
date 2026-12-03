# yabUI 1.2.0

- Unifies the main workspace and menu bar workspace, with a larger menu panel and a wrapping grid of spaces.
- Adds drop-zone guides and approximate split previews for window drags.
- Adds a per-space strip for minimizing, restoring, and moving windows; fixes the restore command.
- Improves scripting-addition status reporting and preserves the configuration and shortcut updates in this release.
- Builds using the active Xcode or Command Line Tools SDK.

## Notes

- Accessibility access is required for the app and its bundled runtime. This build is ad-hoc signed and is not notarized.
- The scripting addition requires reduced System Integrity Protection and additional Apple silicon configuration. Its space operations have known compatibility limitations on macOS 27.
- Drag-and-drop restore and cross-space behavior have not yet been fully validated across configurations.
