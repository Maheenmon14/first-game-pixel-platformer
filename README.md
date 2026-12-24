# First Game Pixel Platformer

A small 2D pixel-art platformer made with **Godot 4.7** and **GDScript**. Run, jump across platforms, collect coins, avoid the mushroom enemies and don't fall off the edge!

![Gameplay screenshot](screenshots/gameplay_01.png)

## Play the game

- **Download (Windows):** go to the [Releases](../../releases) page, download the latest `.zip`, unzip it and run the `.exe`.
- **Run from source:** see [Running the project in Godot](#running-the-project-in-godot) below.

## Controls

| Action | Keys |
| --- | --- |
| Move left | `A` or `Left arrow` |
| Move right | `D` or `Right arrow` |
| Jump | `Space`, `W` or `Up arrow` |

## Features

- Smooth run and jump movement with animated idle, run, jump and death animations
- Cofee beans to collect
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

The project was developed with Git, with regular commits for each feature (player movement, level, enemies, kill zone, and so on). Mistakes were recovered using `git restore` and `git revert`. See the [commit history](../../commits/main) for the full story.

## Credits

- Code, level design and project setup: Maheen memon and https://brackeysgames.itch.io/brackeys-platformer-bundle and watched a youtube tutorial https://www.youtube.com/watch?v=LOhfqjmasi0
- Pixel art: https://brackeysgames.itch.io/brackeys-platformer-bundle
- Music and sounds: (https://brackeysgames.itch.io/brackeys-platformer-bundle)
- Built with the [Godot Engine](https://godotengine.org/)
