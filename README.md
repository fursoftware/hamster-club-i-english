# Hamster Club-i: English translation

A fan-made English translation of **Hamster Club-i** (ハムスター倶楽部-i), a Japan-only PlayStation game by Jorudan
about raising hamsters and entering them in races, fights and a cuteness contest.

| Title screen | Story | Raising | Starting out |
|:---:|:---:|:---:|:---:|
| ![Title screen with the English logo](images/01-title.png) | ![A red-haired boy asking if you have a hamster too](images/02-story.png) | ![Training a hamster called Peanut](images/03-raising.png) | ![The Raising Start splash screen](images/04-raising-start.png) |
| **Fighting** | **Hamsters in space** | **Shooting** | **Sprint** |
| ![Two hamsters about to fight among sunflowers](images/05-fighting.png) | ![Two hamsters flying apart in the space arena](images/06-fighting-knockout.png) | ![Dodging sunflower seeds in the shooting game](images/07-shooting.png) | ![Six hamsters on the starting line](images/08-sprint.png) |
| **Marathon** | **Rivals** | **Pretty Cup** | **Results** |
| ![Running through autumn leaves](images/09-marathon.png) | ![Stage 6 rivals Ryuko and Big Bro](images/10-rival.png) | ![Showing off for the camera in the Pretty Cup](images/11-pretty-cup.png) | ![The marathon results and podium](images/12-results.png) |

## What is translated

- **Text:** the story, raising mode, menus, help messages and memory card screens.
- **Names:** hamsters, people, pretty tricks, abilities and items.
- **Graphics:** the title logo, splash screens, menu captions, headings, buttons and labels.
- **Name entry:** English letters, in upper and lower case.
- **Letter spacing:** the game gave every letter the same width, so its text code was changed to fit English.

## How to play

You need your own copy of the Japanese game (SLPS-03266) as a BIN/CUE disc image. **No game files are included here, so please don't ask for them.**

| Original `.bin` | |
|---|---|
| Size | 165,115,104 bytes |
| CRC32 | `14E5E7B3` |
| SHA-1 | `1c5297564523c576948e10d714dd154ac303cfa0` |

1. Download the `.bps` file from the [`patch`](patch) folder.
2. Open a BPS patcher, such as [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) in your browser or Floating IPS.
3. Choose your original `.bin` and the patch, then apply it.
4. Name the new file `Hamster Club-i (English).bin`.
5. In the same folder, make a text file called `Hamster Club-i (English).cue` containing:

```
FILE "Hamster Club-i (English).bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```

6. Open the `.cue` file in a PlayStation emulator, or copy both files to your console's SD card.

If you have Python 3, you can download this whole repository and use the included script for steps 1 to 4:

    python3 apply_bps.py "Hamster Club-i (Japan).bin" patch/hamster-club-i-english-v1.0.bps "Hamster Club-i (English).bin"

The patched file should be 165,115,104 bytes with CRC32 `CA55FA05`. A CHD image has to be converted back to BIN/CUE before patching.

## Testing

Tested in DuckStation and PCSX-ReARMed, and tried on a SuperStation One. The start of raising mode and the solo sprint, marathon, shooting, fighting and Pretty Cup games have been played in English.

## Known issues

- The whole game has not been played through in English yet. Later raising events, the endings, and Versus Marathon, Battle and Team Match have not been checked in the game. Save often.
- Comic sound effects drawn into the pictures, and a few signs in the backgrounds, are still in Japanese.
- Savestates only work with the version they were made in. Normal memory card saves are fine.

Found a bug or some leftover Japanese? Please open an [issue](../../issues) and say where you were in the game. A screenshot helps a lot.

## Changes

- **v1.0:** First public release.

## Credits

- **fursoftware:** project and testing
- **Claude (Anthropic):** translation, programming and testing
- **Hack**, **Noto Sans**, **Comfortaa** and **Droid Sans**, used for lettering
- **DuckStation** and **PCSX-ReARMed**, used for testing

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Jorudan, Aoba Shuppan or anyone else who made the game.
Hamster Club and the original game belong to their respective owners.
