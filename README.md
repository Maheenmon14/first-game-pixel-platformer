# First Game Pixel Platformer

A small 2D pixel-art platformer made with **Godot 4.7** and **GDScript**. Run, jump across platforms, collect coffee beans, avoid the mushroom enemies and don't fall off the edge!

![Gameplay screenshot](screenshots/gameplay_01.png)

## Play the game

- **Download (Windows):** go to the [Releases](../../releases) page, download the latest `.zip`, unzip it and run the `.exe`.
- **Run from source:** see [Running the project in Godot](#running-the-project-in-godot) below.

### If Windows says "Windows protected your PC"

The game is not digitally signed (a signing certificate costs money), so Windows shows a warning the first time you run a small indie game. The game is safe, and you can run it like this:

1. Download `pixel-platformer-windows.zip` from the [Releases](../../releases) page and right-click it, then choose **Extract All**.
2. Double-click `pixel-platformer.exe`.
3. When the blue **"Windows protected your PC"** box appears, click **More info**.
4. Click **Run anyway**.

You only have to do this once. If your browser blocks the download, choose **Keep** in the download list. You can also read the source code in this repository, or build the game yourself in Godot (see [Running the project in Godot](#running-the-project-in-godot)).

## Controls

| Action | Keys |
| --- | --- |
| Move left | `A` or `Left arrow` |
| Move right | `D` or `Right arrow` |
| Jump | `Space`, `W` or `Up arrow` |

## Features

- Smooth run and jump movement with animated idle, run, jump and death animations
- Coffee beans to collect
- Mushroom enemies that patrol the platforms
- Moving platforms that carry the player
- A kill zone at the bottom of the level: fall in and the death animation plays before the level restarts
- Background music and sound effects through separate Music and SFX audio buses
- A level built with a TileMap and a custom pixel-art tileset

## Screenshots

| Start of the level | Moving platforms | Enemies |
| --- | --- | --- |
| ![Start](screenshots/gameplay_01.png) | ![Platforms](screenshots/gameplay_02.png) | ![Enemies](screenshots/gameplay_03.png) |

## Running the project in Godot

1. Install [Godot 4.7](https://godotengine.org/download) (the standard version, not the .NET one).
2. Clone this repository:
   ```
   git clone https://github.com/Maheenmon14/first-game-pixel-platformer.git
   ```
3. Open Godot, click **Import**, and select the `project.godot` file in the cloned folder.
4. Press **F5** to play.

The first time the project opens, Godot rebuilds its `.godot` cache folder, which can take a few seconds.

## Project structure

```
project.godot          Godot project settings, input map and autoloads
assets/
  fonts/               Fonts
  music/               Background music
  sounds/              Sound effects
  sprites/             Pixel-art sprite sheets and the tileset
scenes/                Scenes: game, player, coin, killzone, mushrooms, platforms, music
scripts/               GDScript files: player, coin, killzone, game manager, mushrooms
screenshots/           Images used in this README
```

## How it works

- `player.gd` handles movement, jumping, animation and the death animation.
- `killzone.gd` detects the player falling, slows time, and restarts the level with a timer.
- `game_manager.gd` keeps track of the game state (for example, the score).
- `Music` is an autoload scene, so the music keeps playing when the level restarts.

## Version control

The project was developed with Git, with regular commits for each feature (player movement, level, enemies, kill zone, and so on). See the [commit history](../../commits/main) for the full story.

## Credits

- Code, level design and project setup: Maheen Memon, following the [Brackeys Godot platformer tutorial](https://www.youtube.com/watch?v=LOhfqjmasi0)
- Pixel art: based on the [Brackeys Platformer Bundle](https://brackeysgames.itch.io/brackeys-platformer-bundle), with custom recoloured and redrawn sprites and tiles (the barista, mushroom enemies, coffee beans, platforms and tileset) made with the help of an AI assistant
- Music and sounds: [Brackeys Platformer Bundle](https://brackeysgames.itch.io/brackeys-platformer-bundle)
- Built with the [Godot Engine](https://godotengine.org/)
