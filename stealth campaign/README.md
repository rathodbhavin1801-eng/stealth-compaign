# STEALTH COMPAIGN - Complete Stealth Action Game

## Overview

A 2D stealth action game built with Pygame. The player completes ten missions,
avoids or defeats enemy robots, collects gems, and reaches the exit only after
every enemy and coin objective is complete.

## Run

1. Install Python 3.10+.
2. Install Pygame:
   `python -m pip install pygame`
3. Run:
   `python main.py`

The main executable is `main.py`. `main1.py` is another/older implementation
copy and is not used by the command above.

## Controls
- WASD / Arrow keys: Move
- Shift: Sprint
- C: Crouch / stealth
- F or Left Mouse: Attack
- Space: Dash
- ESC: Pause
- R: Restart
- M: Main menu

## Included

- Manual attack system with range, direction and cooldown
- Enemy health and different enemy types
- Patrol / Suspicious / Chase / Search AI
- Vision + hearing
- Last known player position
- Player health, armor, stamina, sprint, crouch and dash
- Detection meter
- 10 mission campaign
- Objectives, collectibles, timer and star rating
- Commander/Boss/Target enemy types
- Coins, XP and upgrades
- Persistent save.json
- Editable levels/levels.json
- Menus, settings, pause, replay and progression
- Particle effects and screen-ready architecture

The generated version intentionally uses procedural/vector graphics so it runs without requiring external image assets. Replace/add files under assets/ when you want sprite art, animation frames and professional sound.

## Main Functions and Methods

### Entry point

- `main.py` / `Game.run()` - Starts the Pygame event loop, handles keyboard and
  mouse input, and updates and draws the current game state.
- `if __name__ == "__main__"` - Creates `Game` and calls `run()`.

### Level and save management

- `make_levels()` - Generates the ten built-in mission layouts.
- `load_levels()` - Loads `levels/levels.json`; generates and saves the default
  levels when no valid current level file is available.
- `default_save()` - Creates the default coins, XP, upgrades, unlocks and settings.
- `load_save()` - Loads and migrates saved progress from `save.json`.
- `save_game(data)` - Safely writes progress to `save.json` through a temporary
  file and atomic replacement.

### Core game controller

- `Game.__init__()` - Initializes Pygame, fonts, audio, levels, save data and the
  starting menu state.
- `Game.start_level(n)` - Loads one mission, creates walls, the player, enemies,
  gems, exit and blood box.
- `Game.update()` - Runs movement, stamina, attacks, enemy AI, collection,
  objective, timer and completion logic while a mission is active.
- `Game.complete_level(elapsed)` - Calculates stars and rewards, updates progress,
  unlocks the next level and changes the state to victory.
- `Game.attack()` - Performs the player's assassination attempt and applies
  score, kill and feedback effects.
- `Game.handle_click(pos)` - Processes menu, shop, skin, settings and mission
  button clicks.
- `Game.run()` - Runs the main frame loop at 60 FPS.

### Rendering and interface

- `Game.draw_world()` - Draws the grid, walls, exit, gems, blood box, robots,
  player and particles.
- `Game.draw_hud()` - Displays health, stamina, score, coins, time, objectives
  and detection status.
- `Game.draw()` - Chooses the active menu or gameplay overlay.
- `Game.draw_menu()`, `draw_levels()`, `draw_shop()`, `draw_skins()`,
  `draw_settings()`, `draw_pause()`, `draw_win()` and `draw_gameover()` - Render
  the project's game screens.

### Player

- `Player.move(dx, dy, walls)` - Moves the player and resolves wall collisions.
- `Player.take_damage(dmg)` - Applies armor and health damage with invulnerability.
- `Player.attack(enemies, particles)` - Finds an enemy in the facing cone and
  performs an attack.
- `Player.dash(walls)` - Activates dash movement with a cooldown.
- `Player.update()` - Updates cooldown timers, stamina and animation state.

### Enemy AI

- `Enemy.sees(player, walls)` - Checks distance, field of view and wall occlusion.
- `Enemy.hears(pos, noise, walls)` - Determines whether an enemy hears a noise
  event and whether walls reduce its range.
- `Enemy.update(player, walls, pathfinder, noise_events, particles)` - Updates
  patrol, suspicious, chase and search behavior and enemy attacks.
- `Enemy.take_damage(dmg, particles)` - Reduces health and marks the enemy dead
  when its health reaches zero.

### Support classes

- `SoundManager` - Generates procedural sound effects and background music,
  and controls sound playback.
- `Particle` - Handles visual particle movement and fading.
- `Wall` - Stores and draws a rectangular collision wall.
- `Gem` - Stores a fixed coin/gem position and handles collection drawing.
- `BloodBox` - Provides a health-refill station with a limited reserve.
- `Pathfinder` - Builds a grid and uses A* search to route enemies around walls.
