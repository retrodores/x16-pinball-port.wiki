# Download and play

| Edition | Banked RAM | Download |
| --- | --- | --- |
| Standard | 512 KB | [ZIP](https://github.com/retrodores/x16-pinball-port/releases/download/v1.0/SpaceCmdrX16-2D-Pinball-1.0-512KB.zip) |
| Standard with expanded music | 2 MB | [ZIP](https://github.com/retrodores/x16-pinball-port/releases/download/v1.0/SpaceCmdrX16-2D-Pinball-1.0-2MB.zip) |
| Christmas | 2 MB | [ZIP](https://github.com/retrodores/x16-pinball-port/releases/download/v1.0/SpaceCmdrX16-2D-Pinball-Christmas-1.0-2MB.zip) |

The release targets the 8 MHz 65C02. Choose an edition and extract the ZIP
into its own directory. Keep `PINBALL.PRG` with the companion files.

**Windows** — Put the game directory beside x16emu r49 and its matching
`rom.bin`, then double-click `RUN-WINDOWS.bat` in the game directory.

**Linux and macOS** — With x16emu r49 and its matching ROM, run this from
the extracted directory. Use `-ram 512` for the 512 KB ZIP.

```sh
/path/to/x16emu -rom /path/to/rom.bin -c02 -mhz 8 -ram 2048 -scale 2 -fsroot "$PWD" -prg PINBALL.PRG -run
```

**X16 BASIC** — From the extracted game directory, enter
`LOAD"PINBALL.PRG",8,1` and then `RUN`.

| Key | Action |
| --- | --- |
| Hold and release Space | Charge and launch |
| Z and / | Left and right flippers |
| Up Arrow | Nudge |
| F2 | Start a new game or skip an active opening |
| F3 | Play the demo |
| M | Toggle music |
| Q or Esc | Return to BASIC |

The Christmas table plays a 74-second arrangement of Mykola Leontovych’s
*Shchedryk*, with lamps synchronized to the score. See the included
`MUSIC-CREDITS.txt` for arrangement credits. Some frames exceed the
8 MHz frame budget. The release was tested on Linux x16emu r49.
