# Installing Another Memories, the English translation (v1.0)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Another Memories (Japan)** (SLPS-01431), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Another Memories (Japan) (Track 1).bin` | 620,944,464 bytes | `4342526e9eee96324d655f256fcd24aebf09a9fa` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator such as DuckStation, or a console that runs disc images. Only Track 1 is patched. Put Another Memories (English).cue from the zip next to the patched file and your untouched Track 2 and Track 3, and open that cue.

## What is in the zip

| File | What it is |
|---|---|
| `AnotherMemories-EN-v1.0.xdelta` | The patch |
| `Another Memories (English).cue` | Goes next to the patched file |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Another Memories (Japan) (Track 1).bin`
2. XDelta patch = `AnotherMemories-EN-v1.0.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Another Memories (English) (Track 1).bin`.

### With the command line

```
xdelta3 -d -s "Another Memories (Japan) (Track 1).bin" "AnotherMemories-EN-v1.0.xdelta" "Another Memories (English) (Track 1).bin"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Another Memories (English) (Track 1).bin` | 625,686,096 bytes | `0f5af27cfec10725d8fb9e7154b4c713336718f4` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
