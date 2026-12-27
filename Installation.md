# Installing the Expansion

Back up your save and close the game before you start. If you already have a mod installed for this game, move its folder somewhere safe first. Mixing files from different builds can cause crashes.

## 1. Pick your game and version

Use **1.0** for the base game or **1.2** if you have the 1.2 update installed. If you’re on 1.1, update to 1.2 first. The Expansion doesn’t include the game update.

| Game | Base game | Update 1.2 | Title ID |
| --- | --- | --- | --- |
| Ultra Sun | [UltraSun_v1.0](UltraSun_v1.0) | [UltraSun_v1.2](UltraSun_v1.2) | `00040000001B5000` |
| Ultra Moon | [UltraMoon_v1.0](UltraMoon_v1.0) | [UltraMoon_v1.2](UltraMoon_v1.2) | `00040000001B5100` |

Download the ZIP for your game and version from Releases and extract it. If you downloaded the whole repository, open the folder from the table.

Use **normal outlines** on a Nintendo 3DS and **thin outlines** on an emulator. Both versions include the full expansion.

## 2. Add the Pokémon models

Check the [release notes](https://github.com/Aqua-0/PokemonUSUMExpansion/releases) or the [GameBanana page](https://gamebanana.com/wips/102511) for the model download that goes with your build. If it comes in an archive, extract it first.

Inside the build you picked, open `romfs/a/0` and create a folder named `9` if it’s missing. Put the model file inside it. The file should be named **`4`**, with no extension.

```text
romfs/a/0/9/4
```

If you’re building the models yourself, follow the [build guide](https://github.com/Aqua-0/Gen-Vii-Expansion-Source/blob/main/BUILD.md) to pack the [raw models](https://github.com/Aqua-0/Gen-Vii-Expansion-Models) into that single file.

## 3. Install the mod

### Nintendo 3DS with Luma3DS

1. Hold **SELECT** while turning on the system. Check **Enable game patching**, then press **START** to save and reboot.
2. Power off the system and open the SD card on your computer.
3. Open `luma/titles` and create a folder named with your game’s Title ID from the table.
4. Copy the whole `romfs` folder into it, including the model file.
5. For normal outlines, copy `code.bin` from the **`Normal Outlines`** folder directly into the Title ID folder, beside `romfs`.
6. Put the SD card back in the system and launch the game.

Example for Ultra Sun

```text
luma/titles/00040000001B5000/
├── code.bin
└── romfs/
    ├── Battle.cro
    └── a/0/9/4
```

### Azahar or Citra

1. Right-click the game in the game list and open its mods location. In Azahar, choose **Open → Mods Location**. On Android, press and hold the game to open its options.
2. If the folder already ends in your game’s Title ID, you’re in the right place. Otherwise, open `load/mods` in the emulator’s data folder and create the Title ID folder there.
3. Copy **both `exefs` and `romfs`** directly into the Title ID folder. For thin outlines, keep the included `exefs/code.bin` in place.
4. Restart the emulator and launch the game.

Example for Ultra Moon

```text
load/mods/00040000001B5100/
├── exefs/
│   └── code.bin
└── romfs/
    ├── Battle.cro
    └── a/0/9/4
```

Both examples show only a few files. Keep everything in `romfs`.

## If something looks wrong

- **The game crashes on startup.** Check that your game, installed update and build folder match. Make sure you didn’t copy the version folder itself into the Title ID folder.
- **New Pokémon are missing their models.** Check that `romfs/a/0/9/4` is a file and that you extracted it before copying it over.
- **The wild Pokémon are the same.** That’s expected. The Expansion doesn’t change encounters. You can use [PKHeX for the Expansion](https://github.com/Aqua-0/PKHeX/releases/tag/v1.0) to edit a backup of your save.

For general setup help, see the video guides for [3DS](https://www.youtube.com/watch?v=geTkR1oKbkg), [PC](https://www.youtube.com/watch?v=--GRK4OKSaY) and [Android](https://www.youtube.com/watch?v=wL8NlGGvxJ4).

## Updating or removing the mod

Close the game and move the old mod files out of the Title ID folder before installing a new build. Keep a copy of your model file. If you’re going back to the unmodified game, restore your pre-Expansion save.

[Credits and license](ReadMe.md#credits) · [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
