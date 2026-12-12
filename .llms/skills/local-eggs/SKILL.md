---
name: local-eggs
description: Rules for the egg files and folders of this repo, use it whenever a task adds, renames, moves or edits an egg JSON or a game README.
---

# Egg Rules

## Rules

### Files

- Each game lives in `<game-kebab-case>/pterodactyl/`.
  - It holds one `README.md`, the eggs and any extra config files.
- The egg file is named `egg-<parent folder>.json`.
  - Example: `minecraft-java/pterodactyl/ftb/egg-ftb.json`, not `egg-ftb-modpacksch-server.json`.
- Use plain `mv` to rename, never git commands.

### Egg Names

- JSON files use 2 spaces of indentation.
- Only change the top level `name` line, so the JSON formatting stays as it was.
- A game with a single egg, placed next to the README, uses the plain game name as `name`, with no prefix or ` - `.
  - Example: `Clone Hero`, `Urban Terror`, `Vintage Story`.

### Eggs In Subfolders

- When a game holds more than one egg, each egg gets its own subfolder.
  - The `name` starts with the game name, then ` - `, then the egg name.
  - The egg name is the subfolder name, written with its proper capitalization.
  - It must not have extra words, like `Generic`, `Enhanced` or `Server`.
  - Example: folder `curseforge` gives `Minecraft-Java - CurseForge`, folder `beammp` gives `BeamNG - BeamMP`.
- The game name is written as the game spells it, except `Minecraft-Java`.

### README

- Only one `README.md` per `pterodactyl` folder, none inside the subfolders.
- Every egg link must match the real file name and path.
  - Example: `Egg: [egg-paper.json](paper/egg-paper.json)`.
- Link names go by role, `[Site]`, `[GitHub]` and `[Documentation]`, one per line.
- Update the README links whenever an egg is renamed or moved.
