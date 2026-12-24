# Another Memories (PS1) English translation v1.0

An unofficial fan translation patch for **Another Memories** (Another Memories / アナザー・メモリーズ).
It contains only the changes to the game's files, not the game. You need your own copy of
**Another Memories (Japan)** (SLPS-01431), the Redump version.

Another Memories is a school-life simulation game from Starlight Marry, published by Hearty Robin in Japan in 1998 for the PlayStation. Two years at an academy of magic are played day by day, with classes, jobs, shops and festivals, fully voiced scenes with seven heroines, and card battles against demons. This release has the full game in English.

Jenas Lukelaid and his best friend Besta have left their home town to enter the Academy of Magic in Eldum, the port town of the kingdom of Luftal. On the way a demon hunter saves them from a demon in the forest, and the two years that follow bring lectures, part-time jobs, a cave exam with a partner, a summer trip, the winter festival, a tournament and the strange club of the senior student Mick. Seven girls cross Jenas's path, and the second year takes a different shape on every route.

**[Download the patch (v1.0)](https://github.com/suddenlythis/another-memories-psx-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen, with the English credit above the copyright line.">
</p>

## Progress

Version 1.0: the whole game in English, from the 780 scenes and the endings to the menus, the jobs, the spell book, the card battles, the album and the staff roll.

| Area | Status | Details |
|---|---|---|
| English text system | Done | The game draws one Japanese character per 12-pixel cell. The patch draws two proportional English letters in each cell, so a line holds twice as many letters |
| Story | Done | All 780 scenes the game can reach, over 28,000 lines and choices, every route and every ending |
| Menus and system text | Done | The title menu, the room and the town map, options, save and load, the memory card messages, the spell book, the music player, the jobs and the card battles |
| Pictures with text | Done | The status and job panels, the Yes and No buttons, the save screen, the Ego gauge, the album menu and name plates, and two event pictures with writing |
| Album voices | Done | English subtitles for the 98 spoken lines on the album's voice page, which never had any text |
| Staff roll | Done | The staff roll after the ending |
| Tested on | DuckStation | |

## About the game

| | |
|---|---|
| Released | 13 June 1998, Japan only |
| Genre | Simulation |
| Players | 1 |
| Publisher | Hearty Robin |
| Developer | Starlight Marry |
| Platform | PS1 |
| Product code | SLPS-01431 |

It was never released outside Japan.

Jenas Lukelaid and his best friend Besta have left their home town to enter the Academy of Magic in Eldum, the port town of the kingdom of Luftal. On the way a demon hunter saves them from a demon in the forest, and the two years that follow bring lectures, part-time jobs, a cave exam with a partner, a summer trip, the winter festival, a tournament and the strange club of the senior student Mick. Seven girls cross Jenas's path, and the second year takes a different shape on every route.

## Screenshots

| | |
|---|---|
| ![The opening scene in the forest.](screenshots/02_first_scene.png) | ![A voiced line in the hero's speech panel.](screenshots/03_speech_panel.png) |
| ![A choice in the first fight, with the Ego gauge.](screenshots/04_choice.png) | ![The Academy of Magic in winter.](screenshots/05_academy.png) |
| ![Prince Stanley makes his introduction.](screenshots/06_stanley.png) | ![Jenas's room, where every day starts.](screenshots/07_room.png) |
| ![The status panel, with its labels redrawn in English.](screenshots/08_status_panel.png) | ![The save screen.](screenshots/09_save.png) |
| ![The options screen.](screenshots/10_options.png) | ![The town map of Eldum, with a place description.](screenshots/11_town_map.png) |
| ![Charlotte, in the church.](screenshots/12_charlotte.png) |   |

## How to patch

Short version: patch your `Another Memories (Japan) (Track 1).bin` with the `.xdelta` file and open the result
in a PlayStation emulator such as DuckStation, or a console that runs disc images. Only Track 1 is patched. Put Another Memories (English).cue from the zip next to the patched file and your untouched Track 2 and Track 3, and open that cue.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## About this translation

- The script keeps the tone of the original. That means quick comic banter between Jenas, Besta and Mick, and serious and sad turns late in the story, and every character keeps a voice of their own.
- There are no Japanese honorifics. The distance between people is carried by the wording instead.
- The game has no official English names. Spellings of people and places are ours, such as Jenas Lukelaid, Ariandine Shetranza and Eldum.
- Names are given name first. Spell names follow the game's own English cards, such as CURE and POISON.

## What is in English

- All 780 scenes the game can reach, over 28,000 lines and choices, every route and every ending.
- The title menu, the room, the town map and its 48 place descriptions, options, save and load, the memory card messages.
- The spell book, the music player and its song titles, the 32 jobs with their descriptions, the card battles.
- The status and job panels, the Yes and No buttons, the save screen, the Ego gauge, the album menu and name plates.
- Two event pictures with writing in them, redrawn in English.
- English subtitles for the 98 spoken lines on the album's voice page.
- The title of the save file and the staff roll.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- Two English letters are drawn in each of the game's character cells, so a line holds twice as many letters.
- The scrolling ticker for voiced lines is now a speech panel of up to five lines that fits itself to the text, in the speaker's colour. The voice and the waits are unchanged.
- The script is longer in English, so it was moved to the end of the data track. Track 1 is a little larger than the original.
- The pictures with text listed above were redrawn in English in the style of the original.
- A small addition to the program draws subtitles over the spoken lines on the album's voice page.
- The title screen has the English credit above the copyright line.

## Not translated

- The voices. The spoken lines stay in Japanese, with the English in the text box, the speech panel or the subtitles.
- The maker's name in the logo at the start and on the title screen, which is drawn as a logo.
- The song in the opening movie and the ending song.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-24 | First release. The whole game in English, with subtitles for the album voices. |

---

This is an unofficial, non-commercial fan work. Another Memories and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.
