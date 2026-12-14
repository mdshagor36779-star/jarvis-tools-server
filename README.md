# JARVIS Private Tool Server

> **Private Server (`mdshagor36779-star/jarvis-tools-server`)** — Only you and your JARVIS AI app can access, manage, and download tools from this repository.

## Architecture
- **Catalog (`registry.json`)**: Lists all tools (currently empty: `"tools": []`), their app-style logos, download links, and Gemini AI schemas.
- **Tool Files (`tools/<tool-id>/`)**: Tool runtime scripts, manifests, and icons (large weights go to Private GitHub Releases).
- **Download Storage Target**: Tools & heavy weights download directly to **Google Drive (`JARVIS STORAGE/Tools/<tool-id>/`)** so mobile phone storage stays free.
- **In-App Access**: Open the **TOOLS** panel from the JARVIS AI top bar, connect once with your GitHub Fine-Grained Token (saved securely to your private Firebase workspace), and manage/download tools seamlessly.
