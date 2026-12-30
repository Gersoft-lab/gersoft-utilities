# TONE for the HP 150

Plays tones and tunes on the bell of the HP 150 Touchscreen, one note at a time.

Read the disclaimer in [LICENSE](LICENSE) before use.

## Requirements

- HP 150 Touchscreen
- HP MS-DOS 2.01 or 3.2

In the HP 150 emulator packages of December 2026, the 16 tones have the wrong pitch, so
tunes are not recognizable. They sound right on a real HP 150.

## Files

| File | Role |
|---|---|
| TONE.COM | the program |
| ODE.TUN | Ode to Joy, by Beethoven |
| KING.TUN | In the Hall of the Mountain King, by Grieg |
| TOCCATA.TUN | Toccata in D minor, attributed to Bach: the opening |

## Floppy disk

The directory [floppy](floppy) holds one disk in three formats. It works with MS-DOS 2.01
and 3.2. There is nothing to install: TONE runs from the disk.

| File | For |
|---|---|
| tone10.mfi | MAME |
| tone10.hfe | HxC and Gotek floppy drive emulators |
| tone10_scp.zip | SuperCard Pro, to write a real floppy disk |

The disk was tested in MAME. The HFE and SCP files hold the same sectors, but they have not
been tested on a real HP 150.

## Use

| Command | Effect |
|---|---|
| TONE ODE | plays the file ODE.TUN |
| TONE 4 4 5 6 -:4 0:8 | plays the tones typed |
| TONE | shows the help |

Esc stops the tune.

## Tune files

A tune is an ASCII text file. Its name ends in .TUN.

    ; Ode to Joy
    TEMPO 120
    4 4 5 6    6 5 4 2
    0 0 2 4    4:3 2:1 2:4

| Item | Meaning |
|---|---|
| 4 | tone 4, for a quarter note |
| 4:3 | tone 4, for three eighth notes; the length goes from 1 to 64 |
| -:2 | a silence of two eighth notes |
| TEMPO 120 | quarter notes per minute, 30 to 300; 120 at the start |
| ; | begins a comment |

Items are separated by spaces, commas or new lines. The whole file is checked before the
first note; an error is shown with its line number.

## The 16 tones

The bell has 16 fixed tones, measured here on a real HP 150. They do not form a scale, so
some notes of a tune sound out of key.

Avoid tunes with long notes repeated on the same tone: their rhythm gets lost.

| Tone | Hz | Semitones above tone 0 | Tone | Hz | Semitones above tone 0 |
|---|---|---|---|---|---|
| 0 | 231 | 0.0 | 8 | 416 | 10.2 |
| 1 | 245 | 1.0 | 9 | 462 | 12.0 |
| 2 | 260 | 2.0 | 10 | 520 | 14.0 |
| 3 | 277 | 3.2 | 11 | 594 | 16.3 |
| 4 | 297 | 4.4 | 12 | 693 | 19.0 |
| 5 | 320 | 5.6 | 13 | 832 | 22.2 |
| 6 | 347 | 7.0 | 14 | 1040 | 26.0 |
| 7 | 378 | 8.5 | 15 | 1386 | 31.0 |

## Appendix: turn a known tune into a tune file

Paste this text into an AI assistant, with the name of the tune on the second line:

```text
Write a tune file for TONE.COM, which plays music on the HP 150 computer.
Tune: <name of the tune, or its notes>

The computer plays one note at a time, with these 16 tones only. Tone numbers
are NOT semitones: use this table. Tone = semitones above tone 0:
0=0.0 1=1.0 2=2.0 3=3.2 4=4.4 5=5.6 6=7.0 7=8.5 8=10.2 9=12.0 10=14.0
11=16.3 12=19.0 13=22.2 14=26.0 15=31.0

First work it out, step by step, and show your work:
1. Write the melody as note names with their lengths, without chords.
2. Convert each note to semitones above the lowest note of the melody.
3. Add the same number to all of them. Try 0, 1, 2, 3, 4, 5, 6 and 7, and
   take the one that puts the notes closest to the tones above.
4. Make a table: note, semitones, nearest tone, difference.

File format, plain ASCII text:
- a note is tone:length, the length in eighth notes, a whole number from
  1 to 64; without a length it lasts 2, a quarter note
- a rest is -:length
- items are separated by spaces, one bar per line
- TEMPO n, on its own line, sets the quarter notes per minute, 30 to 300
- a semicolon begins a comment
- if the melody has sixteenth notes, double all lengths and the tempo

Example, the start of the Ode to Joy:
TEMPO 120
4 4 5 6
6 5 4 2
0 0 2 4
4:3 2:1 2:4

Then write the whole file once, from the table, at the end of your answer.
Check it note by note against the table, then list the notes that are more
than half a semitone off. Tell me if the tune has long notes repeated on the
same tone: their rhythm gets lost on this computer.
```

Save the answer as a text file with a name of up to 8 characters, for example TWINKLE.TUN,
and listen to it: an assistant can get a melody wrong. If you have the notes of the tune, give
them instead of its name.

## License

Freeware. See [LICENSE](LICENSE).

Copyright (c) 2026 Pascal Gervaix (Gersoft).
