# JARVIS Public Tool Server

Public catalog for JARVIS tools/skills. Anyone can read the catalog; a GitHub token is optional (only raises API rate limit).

## How it works
- `registry.json` = store catalog (tool cards shown in JARVIS app TOOLS panel).
- `tools/<tool-id>/` = one tool folder (manifest, icon, small files).
- Large bundle = GitHub Release asset per tool tag.
- JARVIS app syncs catalog on open, so **new tools appear without app update**.
- Install saves only that tool to Google Drive: `JARVIS STORAGE/Tools/<tool-id>/`.

## Published tool
- **Game Build Skill** (`game-build-skill`, v1.0.0) — 83 game-development skills + router (Godot, Unity, Unreal, Bevy, Phaser, three.js, Roblox, etc.). Source: https://github.com/gamedev-skills/awesome-gamedev-agent-skills (Apache-2.0).
