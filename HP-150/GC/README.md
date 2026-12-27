# Gersoft Commander and GCARC for the HP 150

A two-panel file manager and an archive extractor for the HP 150 Touchscreen under
HP MS-DOS. Binaries only.

Read the disclaimer in [LICENSE](LICENSE) before use, and back up your data first.

## Requirements

- HP 150 Touchscreen, 256 KB of memory or more
- HP MS-DOS 2.01 or 3.2
- Hard disk and/or floppy disk; the files take about 100 KB

## Gersoft Commander (GC) 0.8

| File | Role |
|---|---|
| GC.COM | starts GC; the program to register in P.A.M. |
| GC.EXE | the program; goes with GC.COM |
| GC.OVL | archive listing (ZIP, ARC, LZH, ARJ, ZOO, RAR, ACE) |
| GC.HLP | help, shown with f1 |
| GC.IN$ | install script for the HP INSTALL program |
| GCARC.EXE | archive extractor, run by GC |

### Installation

Use the install floppy disk below, or copy all the files to the root of an HP 150 floppy
disk. Then choose one of these:

- **Root of the hard disk, MS-DOS 2.01 and 3.2.** Run INSTALL from P.A.M., from the floppy
  disk to the hard disk. GC then appears in P.A.M.
- **Another directory, MS-DOS 3.2.** Create the directory first, for example A:\GC. Run
  INSTALL and select it with Choose Dir as the TO directory. GC then appears in P.A.M.
- **Another directory, MS-DOS 2.01.** Create the directory, copy the files into it, and add
  it to the PATH. Start GC from the MS-DOS prompt: P.A.M. can only start it from the root.
  GC.INI is then read and saved in the directory where GC is started.

### Install floppy disk

The directory [floppy](floppy) holds one install disk in three formats. It works with
MS-DOS 2.01 and 3.2.

| File | For |
|---|---|
| gc08.mfi | MAME |
| gc08.hfe | HxC and Gotek floppy drive emulators |
| gc08_scp.zip | SuperCard Pro, to write a real floppy disk |

The disk was tested in MAME. The HFE and SCP files hold the same sectors, but they have not
been tested on a real HP 150.

### Main keys

Tab switches panels; f3 view, f4 edit, f5 copy, f6 rename or move, f7 make directory, f8
delete. F9 (menus) is the Clear line key, F10 (quit) is Clear display. Shift+F9 saves the
settings to GC.INI. Full key list: f1.

Archives open like directories; f5 inside one extracts the marked files and directories into
the other panel, or the whole archive when nothing is marked. On exit, DOS is left in the
directory of the active panel.

### Known issue

MS-DOS 3.2, GC started from P.A.M.: before you quit GC, make a panel on the hard disk
active. If the active panel is on a floppy disk without COMMAND.COM, P.A.M. cannot load the
command processor.

## GCARC 1.0

GC runs it, and it also runs on its own:

    GCARC x archive [dest\] [mask...] [@list] [/O]
    GCARC l archive

The destination directory must exist, and its name must end with a backslash. Existing files
are kept unless /O is given. @list is a text file that names what to extract: its first line
is a directory of the archive ending with a backslash, or empty; each line after it is a file
or directory in there.

| Format | Extracted |
|---|---|
| ZIP | stored, shrunk, imploded, deflated |
| ARC | types 1 to 9 |
| LZH | lh0, lz4, lh1, lh4, lh5 |
| ARJ | methods 0 to 4 |
| ZOO | methods 0 to 2 |
| RAR | 1.5 to 2.x |
| ACE | 1.x |

With 256 KB of memory, start GC from the MS-DOS prompt to extract older ZIP and ARC
archives and large RAR and ACE files: P.A.M. leaves too little memory for them. GCARC
reports each file it could not extract.

The CRC of each file is checked. RAR 3.x and ACE 2.x archives are listed only, except the
stored files of RAR 3.x. Multi-volume and encrypted archives are not supported.

Exit codes: 0 done, 1 usage, 2 archive unreadable or not supported, 3 a file not extracted,
4 disk error, 5 Ctrl-Break.

## Credits

GCARC uses modified code from UnRAR by Alexander Roshal, UNACE 1.2b by Marcel Lemke, Lhasa
by Simon Howard, Deark by Jason Summers and puff by Mark Adler. LZH and ARJ decompression is
also based on ar002 by Haruhiko Okumura and UNARJ by ARJ Software, Inc. See LICENSE.

## License

Freeware. See [LICENSE](LICENSE).

Copyright (c) 2026 Pascal Gervaix (Gersoft).
