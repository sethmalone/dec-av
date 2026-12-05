# ⚠️ PUBLIC REPOSITORY — SECURITY NOTICE

**Do not commit usernames used for authentication, passwords, tokens, API keys, Wi-Fi credentials, sensitive configurations, unredacted device exports, or private information.** Review photographs and screenshots before publishing. All contributors and AI agents must follow [AGENTS.md](AGENTS.md).

# DEC AV

An evolving, public reference for the DEC audio system: architecture, equipment, signal flow, operating procedures, and follow-up verification items.

## Network terminology

**DEC SoundGrid Network** is the standard name for the dedicated Ethernet network carrying SoundGrid traffic. Use **SoundGrid LAN** as its short label in diagrams. This is distinct from general internet connectivity and from other audio/control connections (such as AES50 and P16). The physical inter-switch cable path and exact device ports are not yet verified.


## Website

Live GitHub Pages URL: `https://sethmalone.github.io/dec-av/`

The website is `index.html`, a standalone responsive HTML page with no external dependencies. It includes a working clickable architecture diagram. Connections are classified as confirmed, reported, inferred, or unknown.

## Publishing

1. Create a **public** GitHub repository named `dec-av` owned by the **personal** account `sethmalone` (not an employer organization).
2. Add the files in this project to the repository root.
3. In GitHub, open **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)` and save.
4. After deployment, visit the URL above.

## Editing

Propose changes via pull requests. Do not publish sensitive configuration backups. Verify technical details before changing their status from inferred or reported to confirmed.

## Alpha limitations

This initial version documents the architecture described in interviews; it is not a substitute for physical cable tracing, console scene inspection, or on-site validation. Photos and full startup/shutdown procedures can be added after review.
