# Shunim: working rules

Goal: the cheapest workflow that is still correct. Never trade away quality, performance, needed tests or game features to save tokens.

## Where things are (do not rediscover)
- This repo only serves updates: `update.json` plus encrypted `shunim-X.Y.Z.bin` files. Never open, search or diff the `.bin` files. Change these files only when releasing.
- Game source (Godot 4.7, GDScript) is not here. It is in `/mnt/project-files/shunim-game/Shunim-<version>-source.zip`; use the version in `update.json`. Unzip one copy to local disk and reuse it.
- Work waiting for the next release is in `/mnt/project-files/shunim-game/*-for-<version>/`; read its `READ-ME.md`, not the whole patch.
- In the source: `scripts/` game code, `tools/` tests and asset generators, `shaders/`, `assets/`. The "Change the game" section of its `README.md` maps features to files and tests; grep there first.
- This repo is public: never put passwords, keys or private details in it.

## Reading
- Grep for the symbol, then read only that range. `duplex.gd`, `island.gd`, `house.gd`, `player.gd`, `bot.gd` and `hud.gd` are large; do not read them whole unless the task needs it.
- Do not reread a file or rescan folders unless something changed or the content is no longer in context.
- Never list or search all of `/mnt/project-files`; use exact paths.
- Skip `assets/`, `licenses/`, `*.import`, `*.uid`, `.godot/` and `build/` unless the task is about them.
- Limit output with `head`, `grep` or `--stat`. Send long logs to a file and read only the errors.

## Editing
- Make small targeted edits. Do not rewrite whole files, reformat, or refactor beyond the request.
- Keep earlier decisions and existing patterns. Ask only when the answer changes the result.

## Running
- Batch independent commands. Do not repeat a command whose inputs have not changed.
- After a change, run the tests in `tools/` that cover it; after a failure, rerun only what failed. Run all relevant tests once before a release.
- Export a build only for a release or when the change can only be checked in one.
- Take screenshots only for visual changes, as few and as small as will show the result.

## Context
- Load skills, connectors, docs and web pages only when the task needs them. Use subagents only when asked.
- Keep replies short: result, what was tested, what is still open. No pasted code or step-by-step recaps.
- When compacting or handing off, keep only: goal, decisions, files changed, test results, next step.
- Keep this file stable so prompt caching works. Change it only when a rule here is wrong or the user asks.
