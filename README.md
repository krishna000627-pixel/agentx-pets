# AgentX Pets

Pet catalog for **[AgentX](https://github.com/krishna000627-pixel/agentx)** (`dev.agentx`).

## How it works
- `index.json` (`format: agentx-pet-index`) lists every available pet, preview image, zip pack, and SHA-256 checksum.
- `pets/` holds the built-in pet sources and assets.
- `dist/` holds packaged zip archives downloaded by AgentX's online Pet Store.
- `FORMAT.md` documents the pet animation format (including playful `whip` animations and `lines.whip` used by `pet_whip`).

## Usage in AgentX
- Creating, editing, playing, whipping (`pet_whip`), importing, and exporting pets all work **offline inside AgentX**.
- The online **Pet Store** tab loads `krishna000627-pixel/agentx-pets` automatically for browsing and installing shared packs.
