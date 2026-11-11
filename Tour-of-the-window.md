<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DeLFuS77/NXPress/main/docs/screenshots/compress-dark.png">
  <img src="https://raw.githubusercontent.com/DeLFuS77/NXPress/main/docs/screenshots/compress-light.png" alt="Compress at work: the list of games with their covers, the bar of each file in its steps, the speed and the time left" width="880">
</picture>

The window has three parts: the menu of sections on the left, the list of files in the middle and the options of the section on the right. The name and the version of NXPress are in the title of the window; a bar above the list shows only when a new version is out.

### The sections

| Group | Section | What it does |
|---|---|---|
| Space | Compress | NSP and XCI to NSZ and XCZ. Every file is checked before it gets its name |
| | Decompress | NSZ and XCZ to NSP and XCI, for the installers and emulators that do not read NSZ |
| | Recompress | An NSZ or XCZ again, solid or in blocks or at another level, without the NSP in between and without keys |
| | Trim | The padding at the end of XCI files and the delta fragments of updates, which installers do not use |
| Organize | Combine | A game with its updates and DLC in one SuperNSP (or in its XCI), or a whole collection in a SuperNSP per game |
| | Split | A SuperNSP into one file per title, byte for byte |
| | FAT32 | A file over 4 GB to a folder of parts for a FAT32 microSD, and back |
| | Convert | XCI and XCZ to NSP and NSZ |
| | Rename | Names each file by what it holds, with a template |
| Check | Verify | Checks the files by their hashes, by the signature of Nintendo or both, and against a DAT |
| | Details | The titles of a file, how it is stored and what it works with |

### The list

- Files and folders are added by dropping them on the window, with **Add files** and **Add folder**, or from "Send to" on Windows.
- Each game shows with its cover, name, title ID and version. Over its cover a card shows the publisher, the version, the titles of each kind, the firmware it needs and its languages.
- It shows as a **List** or as **Covers**, and sorts with a click on File, Size or State; the work follows that order.
- On a right click each file has a menu: Show in folder, Copy title ID, Copy name, Copy path, Verify only this and Remove from list. Removing a file is undone with Ctrl+Z.
- The list warns of what is good to know before starting: an update with a newer one beside it, a title given twice and, in Combine, an update or DLC without its game or a DLC that needs a newer version of its game.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DeLFuS77/NXPress/main/docs/screenshots/grid-dark.png">
  <img src="https://raw.githubusercontent.com/DeLFuS77/NXPress/main/docs/screenshots/grid-light.png" alt="The list as a grid of covers, filling up with the progress of each file" width="880">
</picture>

### While it works

- Each file has its bar split in its steps: the work in orange and the check in green.
- Below, the window shows the total, the speed of the last minute and the time left. On Windows the button of the taskbar shows the progress too.
- **Pause** and **Cancel** stop the work. When the window is closed with files at work, NXPress asks first and removes what was half written.
- **Turn off when done** turns the computer off once the work is done, failed files or not. When a program keeps the computer on, NXPress tells it and offers to force it.
- When a file fails or is modified, **What to do** tells the most likely cause, with **Copy the detail**.

### At the end

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DeLFuS77/NXPress/main/docs/screenshots/done-dark.png">
  <img src="https://raw.githubusercontent.com/DeLFuS77/NXPress/main/docs/screenshots/done-light.png" alt="The card at the end of a work: the space saved and the files that saved the most" width="880">
</picture>

A card tells the space saved and the files that saved the most. **Copy report** puts the result of every file on the clipboard, to paste in an issue, and **Last report**, in Settings, shows it again later. Once a work has saved space, the empty list tells what NXPress has saved since always; it does not show it each time NXPress opens.

### The options of Compress

- **Saved settings**: keeps the level, the kind, the threads and the files at once under a name.
- **Compression level**: from 1 to 19, with three buttons (Light 1–6, Medium 7–14 and Maximum 15–19) and two bars that show what is won in size and lost in speed. **Compare the levels on this computer** compresses samples of the files at each level and tells the size and the time of each one, writing nothing.
- **Made for**: Installers (solid) or Emulators and installers (in blocks); see [Compatibility](Compatibility). Below it, the experimental **Optimize for install**: each game with its update into one NSZ that takes the least room installed (see [Compression](Compression#optimize-for-install-experimental)). Turned on, the list takes NSZ and XCZ files too.
- **New files**: **Save to** (next to each file, or another folder), **Replace files already there** and **Delete originals once checked**.
- **Automatic › Watch the folders added**: new files copied into them are worked on by themselves, until Stop is pressed.
- **Advanced**: threads per file, files at once, **Low priority**, **Measure this PC**, which tries settings and keeps the fastest, and the experimental **Extra compression, NXPress only** (see [Compression](Compression#extra-compression-experimental)).
- **Estimate** tells the size and the time a compression would give, from samples, writing nothing.

### Combine

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DeLFuS77/NXPress/main/docs/screenshots/combine-dark.png">
  <img src="https://raw.githubusercontent.com/DeLFuS77/NXPress/main/docs/screenshots/combine-light.png" alt="Combine: the games to combine, each with its files" width="880">
</picture>

- **A SuperNSP per game**: a whole collection gets one file per game, with its updates and DLC, found by the title IDs inside the files and not by their names. **Games to combine** tells how many files each one has, and any of them can be left out.
- **One file with everything**: all the files given in one SuperNSP, or in the XCI when there is one among them.
- Both go next to the files or into the folder chosen, named by a template: `{name} [{id}][v{version}] ({contents})` by default, which gives `Game [0100…][v65536] (1G+1U+2D).nsp`. Its fields are the ones of [Rename](#rename).
- A folder dropped or chosen is combined as what it holds: its pack goes next to it, not inside it. In a collection with each game in a folder of its own (and its updates and DLC in folders inside), the SuperNSP of each game goes next to its folder. Files added one by one, or a folder with the files of several games together, keep their packs next to the files.

### Rename

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DeLFuS77/NXPress/main/docs/screenshots/rename-dark.png">
  <img src="https://raw.githubusercontent.com/DeLFuS77/NXPress/main/docs/screenshots/rename-light.png" alt="Rename: the new name of each file, shown before anything is renamed" width="880">
</picture>

The fields of the template are in a table under it, each with what it writes and an example. Each one also works as Switch Library Manager writes it, in capitals, so its templates work as they are:

| Field | In capitals | What it writes | Example |
|---|---|---|---|
| `{name}` | `{TITLE_NAME}` | The name of the game | Moonlit Orchard |
| `{id}` | `{TITLE_ID}` | Its title ID | 0100A1B2C3D40000 |
| `{version}` | `{VERSION}` | Its version number; with updates, the one of the newest | 131072 |
| `{version_txt}` | `{VERSION_TXT}` | Its version as the game shows it | 1.0.5 |
| `{type}` | `{TYPE}` | What it is: the game, an update or a DLC | BASE, UPD or DLC |
| `{titles}` | | How many titles it holds | 4 |
| `{contents}` | `{PACKAGE_CONTENTS}` | The games, updates and DLC it holds | 1G+1U+2D |
| `{size_gb}` | `{SIZE_GB}` | Its size in GB | 2.7GB |
| `{size_mb}` | `{SIZE_MB}` | Its size in MB | 2650MB |
| `{dlc_number}` | `{DLC_NUMBER}` | The number of a DLC in its game; empty for other files | 1 |

`{REGION}` and `{DLC_NAME}`, which Switch Library Manager takes from its list of titles, are left empty, and the extension is kept. The list shows the new name of each file before anything is renamed. **Keep the names that already have their title ID** leaves as they are the files that have it in brackets.

### Verify and Details

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DeLFuS77/NXPress/main/docs/screenshots/details-dark.png">
  <img src="https://raw.githubusercontent.com/DeLFuS77/NXPress/main/docs/screenshots/details-light.png" alt="Details: each file beside its size as NSP or XCI, and what it works with" width="880">
</picture>

In **What to check**, Verify has three levels: **Hash** (every NCA by its hashes), **Signature** (the signature of Nintendo on the header of every NCA, in seconds) or **Both**. A file whose data is damaged is **Failed**, in red. One whose NCA are not signed by Nintendo while nothing is damaged is **Modified**, in orange: a tool rewrote it (to take out its rights ID, for example), and it usually installs and plays. With **Both**, the hashes are checked even when the signature fails, so only damage makes a file fail. With **Compare with a DAT** (the XML of Logiqx, as No-Intro publishes them) it also tells whether each file is a dump the list has. NXPress remembers the files already checked and does not read them again while they do not change, unless **Check again files already checked** is on.

Details shows each file beside its size as NSP or XCI, how it is stored and which installers and emulators it works with.

### Settings

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DeLFuS77/NXPress/main/docs/screenshots/settings-dark.png">
  <img src="https://raw.githubusercontent.com/DeLFuS77/NXPress/main/docs/screenshots/settings-light.png" alt="Settings: the keys, the look, the sound when the work is done and the keyboard shortcuts" width="880">
</picture>

- **prod.keys**: the file of keys in use.
- **Look**: the theme (Auto, Light or Dark) and the language.
- **When the work is done**: a sound (the one of NXPress or one of your own, up to 5 MB) and the last report.
- **Keyboard shortcuts**: Ctrl+O add files, Ctrl+Shift+O add folder, Ctrl+Enter start or stop, Ctrl+, settings, Ctrl+Z undo.
- **The app**: **Look for new versions on GitHub** and, on Windows, **Add NXPress to "Send to" in the Explorer**.
