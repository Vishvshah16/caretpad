# Caretpad

A native macOS text and code editor inspired by Notepad++.
Not affiliated with or endorsed by Notepad++.

Version 1.2 has:

- Tabs, open/save, and saves that preserve each file's encoding and line endings
- Open tabs, including unsaved ones, come back after quitting or a crash
- Code folding
- Column selection, several cursors at once, and a Column Editor for text and numbers
- A built-in terminal for each open file, with clickable errors
- Run File, with your own command for each language
- Snippets with places to fill in
- Marks beside lines changed since the last Git commit
- Line tools (duplicate, delete, move, sort, remove duplicates, trim), Toggle Comment and Convert Case
- Go to Line, Open Recent, bookmarks, and Mark to highlight matches
- Encoding and line ending conversion
- Settings for the font, tabs or spaces, and new files; custom shortcuts, also for saved macros
- Seven color themes, in light and dark
- Folder sidebar and split view, both remembered between launches
- Macros: record, replay, repeat until the end of the file, and save
- Compare two files side by side, or a file with its saved or committed version
- Function List and Document Map
- Autocomplete, bracket matching, and highlighting of the selected word
- Syntax highlighting, word wrap, zoom, and visible whitespace
- Find and replace with normal, extended (`\n`, `\t`, `\x41`) and regular expression modes
- Find in Files, and Replace in Files with a preview and undo
- Monitoring (`tail -f`) for log files
- Auto-indent, and automatic closing of brackets and quotes
- Format and compress JSON (Control+Option+Shift+M and C)

## Build

Needs macOS 13 or later and the Swift 6 Command Line Tools (Xcode is not required).

```sh
./scripts/build-app.sh   # creates dist/Caretpad.app
./scripts/make-dmg.sh    # packages it as dist/Caretpad-<version>.dmg
./scripts/make-pkg.sh    # packages it as dist/Caretpad-<version>.pkg, a double-click installer
./scripts/test.sh        # runs the tests
```

The build is signed ad hoc, for local use only.

## Layout

- `Sources/Caretpad`: the AppKit app
- `Sources/CaretpadCore`: encodings, line endings and language definitions
- `Sources/CLexillaShim`: C wrapper for creating Lexilla lexers from Swift
- `Vendor`: Scintilla and Lexilla sources

## License

Copyright © 2026 Vishva Shah. Free to download and use. Modification and redistribution are not permitted; see
[LICENSE](LICENSE). Third-party components are listed in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
