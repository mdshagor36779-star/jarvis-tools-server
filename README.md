# JARVIS Public Tool Server

> **Public Server (`mdshagor36779-star/jarvis-tools-server`)** — anyone can read the catalog and download tools. A GitHub token is optional (it only raises the API rate limit). Tools download directly into the user's Google Drive at `JARVIS STORAGE/Tools/<tool-id>/`.

## Architecture
- **Catalog (`registry.json`)**: Public list of tools, app-style logos, download links and Gemini AI schemas.
- **Tool Files (`tools/<tool-id>/`)**: Runtime scripts, manifests, icons and skill bundles. Large bundles are attached to public GitHub Releases.
- **Download Storage Target**: Tools and heavy weights download directly to **Google Drive (`JARVIS STORAGE/Tools/<tool-id>/`)** so mobile phone storage stays free.
- **In-App Access**: Open the **TOOLS** panel from the JARVIS AI top bar. The public catalog syncs without a token; optionally add a GitHub Fine-Grained Token in **ACCESS** for a higher rate limit.

## Published tools
- **`fast-game-tool` v1.0.0** — 83 game-development agent skills (router + Game Loop + Godot/Unity/Unreal/Bevy/Phaser/three.js/Roblox and more), built from [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) (Apache-2.0). The full bundle is a public release asset; the router skill and manifest are in this repo.
