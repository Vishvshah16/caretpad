# Caretpad

A native macOS text and code editor inspired by Notepad++.
Not affiliated with or endorsed by Notepad++.

## Install

1. Download the `.pkg` file from the [latest release](https://github.com/Vishvshah16/caretpad/releases/latest) and open it.
2. macOS will say it can't verify the file, because Caretpad isn't registered with Apple yet. Click **Done**, not Move to Trash.
3. Open **System Settings → Privacy & Security** and scroll down to **Security**.
4. Next to the message about Caretpad, click **Open Anyway**. Confirm, and enter your Mac password if asked.
5. Follow the installer, then open Caretpad from your Applications folder.

If you don't see **Open Anyway**, open the `.pkg` file again and go back to Settings. The button only shows for about an hour.

Needs macOS 13 or later and a Mac with Apple silicon (M1 or newer).

## Features

- Tabs, open/save, and saves that preserve each file's encoding and line endings
- Open tabs, including unsaved ones, come back after quitting or a crash
- Local history: compare with or go back to earlier saves of a file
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
- Quick Open for files, and a command palette for everything in the menus
- Folder sidebar, where you can create, rename, move and delete files
- Split view
- Print, or save as PDF, with colors and line numbers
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

## Updates

Once a day, Caretpad asks GitHub for the newest version number and shows a note in the status bar if there is one. It sends nothing
about you or your files, and never installs anything by itself. You can turn this off in Settings → Editing.

## Local history

Caretpad keeps earlier versions of the files you save for 90 days, in a private folder on your Mac. They are never sent anywhere. You can
delete them or turn this off in Settings → Editing.

## Report a problem

Choose Help → Report a Problem in Caretpad, or use the [Issues](https://github.com/Vishvshah16/caretpad/issues) page. You need a free GitHub account.

## License

Copyright © 2026 Vishva Shah. Free to download and use. Modification and redistribution are not permitted; see
[LICENSE](LICENSE). Third-party components are listed in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
