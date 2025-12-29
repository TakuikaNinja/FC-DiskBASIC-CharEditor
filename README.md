# Character Editor for Famicom Disk BASIC

This is a [Disk BASIC](https://github.com/TakuikaNinja/FC-DiskBASIC) typein program for a character editor archived from ファミコン改造マニュアル (Famicom Hacking/Modding Manual) Vol. 3. This program requires the extra program memory and CHR-RAM provided by the unofficial Famicom Disk System port from the same magazine.

This repository contains the typein source as a `.bas` file, which was converted from cassette tape data via this web tool: https://hvc7.dev/fbtt/ 

## Usage

1. Load/enter the program. Saving the program to tape is recommended for repeat usage.
2. `RUN` the program.
3. A menu screen will appear. Enter a number to select the desired option.

Notes:
- The original listing contains several errors, which have been corrected here to make the program function correctly. The errors consist of missing ":" characters, an incorrect `FOR ... TO ...` statement in line 1420, and an unnecessary line 1. A missing dakuten in the tape load message has also been corrected.
- The `{xx}` sections in the listing are literal character values encoded in hexadecimal by the aforementioned conversion tool. The original listing denotes these with an "@" symbol followed by the decimal value and instructs the reader to enter them by mapping characters to the function keys via the `KEY1,CHR$(num)` command (where num is the decimal value). Example: `{FF}` = `@255` = output of F1 key after `KEY1,CHR$(255)`

### Menu Screen

![Menu screen](/img/menu.png)

Options:
1. Character Creation (キャラクター　セイサク)
2. Save character data to tape
3. Load character data from tape

### Character Creation

![Editor screen](/img/editor.png)

Most of the controls are explained on the right-hand side of the editor screen. Be sure to check/adjust the emulator's Family BASIC keyboard mapping before pressing these, as the escape key is sometimes mapped to the emulator's pause function.

- Cursor/Arrow keys: Move the cursor.
- RETURN: Cycle the cursor's current colour. There are 3 opaque colours to choose from.
- ESC: Plot a dot at the cursor's location with the selected colour.
- V: Go to "Address set or data". Up & Down cursor/arrow keys change the V-RAM address, ESC sets the address and displays a Y/N prompt to ask whether or not data at that address should be loaded into the working character. (Y to load the data, N to skip the load)
- HOME: Go to "V-RAM set". A Y/N prompt is displayed to ask whether or not the working character should be written to the specified V-RAM address. (Y to write the data, N to cancel) WAIT for the writes to finish and press any key once the "END" text appears.
- CLR ("CLS", SHIFT+HOME): Clear the working character.
- SPACE: Clear the dot at the cursor's location. Cleared/transparent dots are represented with an "O".
- R: Return to the menu screen.

### Save Character Data

![Save screen](/img/save.png)

1. A prompt will appear asking to press RETURN to begin the tape save process. (テープ　SAVE　ノカイシ=RETURN KEY)
2. Set up the desired tape for recording before pressing RETURN.
3. A "WRITING" message will display the progress with a block number ranging from 0 to 31.
4. The program will automatically return to the menu screen upon completion.

### Load Character Data

![Load screen](/img/load.png)

1. A prompt will appear asking to play the tape data for loading. (テープヲロードサセテクダサイ。)
2. Set up the desired tape for playback.
3. A "LOADING" message will display the progress with a block number ranging from 0 to 31.
4. The program will automatically return to the menu screen upon completion.

## Attributions

Family BASIC/NS-HUBASIC (C) 1984 Nintendo/Sharp/Hudson. 

ファミコン改造マニュアル Vol.3 Disk BASIC & Character Editor
- Article Author: 熊沢文幸 (Fumiyuki Kumazawa)
- Editor: 丹治佐一 (Saichi Tanji)
- Published: 1988-07
- Publisher: 三才ブックス (Sansai Books)

This project is purely for preservation, demonstration, and educational purposes.

## Acknowledgements

- Thanks to forple, who scanned the typein pages.
- Forum discussion: https://forums.nesdev.org/viewtopic.php?t=25171
- [Mesen2](https://www.mesen.ca/) was used for program testing/debugging.

