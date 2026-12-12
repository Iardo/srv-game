# LLM Config

This folder is the one real copy of every rule, skill, and script that LLMs coding agents use in this repo.

## Why `.llms/`

Different tools look for this content in different places.
Keeping two separate copies would drift out of sync, so instead the other tools configuration folders are junctions (Windows) or symlinks (Linux/macOS) pointing back at this folder, and the root configurations are a hardlink to `.llms/AGENTS.md`. Edit a file once, in here, and every tool sees the change.

## Folders

| Folder        | What it's for                                                                                        |
| ------------- | ---------------------------------------------------------------------------------------------------- |
| `plans/`      | Implementation plans, one per spec                                                                   |
| `rules/`      | Instructions loaded into every task automatically, any `.md` file here counts                        |
| `skills/`     | Reference docs an agent reads on demand, when a task touches the area it covers, see the table below |
| `specs/`      | Specs that describe what to build                                                                    |
| `workflows/`  | Reserved for future use, empty for now                                                               |

The file `env.md` stores global variables the project uses internally, for skills to read.

## Setup

After cloning this repo, run one of these once to create the links and the root `CLAUDE.md` link:

```bash
.llms/linkdirs.sh    # Linux/MacOS
.llms/linkdirs.bat   # Windows
```

Safe to re-run any time, for example if a link ever gets deleted by accident.

## Available Skills

Each skill under `.llms/skills/` is listed here with its path and what it covers.

| Skill                                    | What it covers                                                         |
| ---------------------------------------- | ---------------------------------------------------------------------- |
| [local-eggs](skills/local-eggs/SKILL.md) | Egg file names, folder structure, egg titles and READMEs of every game |
