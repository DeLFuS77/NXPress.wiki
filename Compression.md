### Solid or in blocks

| | Solid (the default) | In blocks (`-B`) |
|---|---|---|
| Size | The smallest | A little bigger |
| Installers | All: DBI, Tinfoil, Awoo, CyberFoil, Sphaira | All but Awoo |
| Emulators that read NSZ | Decompress it first | Run it as it is |
| XCZ | — | Always in blocks, as nsz writes them |

In the window it is chosen in **Made for**: Installers or Emulators and installers. **Recompress** turns an NSZ from solid to blocks, or to another level, without the NSP in between.

### The level

It goes from 1 to 19. The buttons group it in three bands: **Light** (1–6), **Medium** (7–14) and **Maximum** (15–19). 18, the default of nsz, is the one of NXPress: 19 makes the files barely smaller and takes much longer. Above 19 the zstd window would grow past the 8 MiB installers decompress with, so NXPress uses 19.

Three tools help to choose, and none of them writes anything:

- **Estimate** (`--estimate`): the size and the time a compression would give, from samples of each file.
- **Compare the levels on this computer** (`--estimate --levels`): the same at the levels 3, 9, 12, 15, 18 and 19.
- **Measure this PC** (`--measure`): tries threads and files at once on a few seconds of a game of the list and keeps the fastest. It takes a heavier setting only when it is at least 5% faster, and says why it keeps the lighter one.

### How every file is checked

1. While the original is read, every NCA is hashed.
2. The new file is written under a hidden name and saved to the disk.
3. It is decompressed again, and every NCA has to give back its original hash. When an NCA rewritten by a tool no longer matches its content ID, its hash trees are checked, as hactool does.
4. Only then does it get its name. With **Delete originals once checked** (`--rm-source`), the original is deleted only when its new file passed the whole check. One that could be checked only in part never replaces its original.

A new file never takes the place of an original or of another file of the same work, and a power cut does not lose a game: the new file is on the disk before it takes its name and before an original is deleted.

### Games that are skipped

Some games have nothing to compress and are marked **Skipped**, with why: a game in sparse storage, which no compressor reads yet and which installs as it is; sections with an encryption NXPress does not read; NCA files with no game data; or a file compressed already, under another name.
