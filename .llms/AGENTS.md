# srv-game

Collection of game server configs for Pterodactyl and Calagopus.
Each game has its own folder with a README and its egg files.

Rules for how anything in this project is written.
These apply always, to every file, comment, docstring, and skill, and are loaded here so they are never missed.

## Environment file

The file `.llms/env.md` stores global variables the project uses internally.
They are not necessarily defined anywhere else, like a shell or a `.env` file.
Skills read them to get context about the project, so keep the file up to date.

## Reference skills

These hold the project's own rules and data.
They are not loaded up front, read the one that covers the area a task touches, before starting on it.

| Skill                                      | What it covers                                                              |
| ------------------------------------------ | --------------------------------------------------------------------------- |
| [local-eggs](skills/local-eggs/SKILL.md)   | Egg file names, folder structure, egg titles and READMEs of every game      |
