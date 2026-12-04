<p align="center">
  <img src="assets/velo_logo.svg" alt="Velo logo" width="140" height="140">
</p>

# Velo

**Private, peer-to-peer voice, screen sharing, and chat for Windows 11.**

Velo connects you directly to your friends' PCs with end-to-end encryption — no central servers storing your messages, no subscriptions, and no bloated browser shell.

---

## What You Can Do in Velo

- **Sections & Voice Channel Chats** — Group text and voice channels under your own section headings and drag channels and sections to reorder them. Every voice channel has its own text chat too: hover it and click the chat button.
- **Message Editing, Spoilers & Picture Editor** — Edit messages right where they are, copy them from the hover toolbar, see who reacted by hovering a reaction, and mark pictures as spoilers (blurred until clicked). Rename and crop pictures before you send them.
- **Custom Look & Resizable Panels** — Pick custom accent and background theme colours in **Settings → Appearance**, scale the UI from 75% to 175% (`Ctrl + = / - / 0`), and drag panel edges to resize your channel, DM, and member lists.
- **Rich Profiles & Animated GIFs** — Edit your profile right on a live preview of your profile card in **Settings → My Profile**: picture, name, "About me" bio, and a banner picture (with crop) or colour. Animated GIF avatars, banners, and server icons are supported.
- **Watch Several Shares at Once** — Watch multiple screen shares together with their sound mixed, each with its own volume and mute. Click a share to put it on the big screen, right-click it for more controls, pop it out into its own window or go fullscreen, drag the mini player anywhere over chat, and see who's watching each share.
- **Sharp Screen Sharing & Text Clarity Mode** — Share your screen or a specific game/window with its sound included in 1080p60, 1440p60, or sharp **Text clarity** mode for code and documents, with quick share mute & volume controls.
- **Crystal-Clear Voice & Custom Hotkeys** — Hop into server voice channels or DM calls with **DeepFilterNet** AI noise suppression, echo cancellation, mic & master volume sliders, Mute / Deafen / Push-to-Talk hotkeys bound to any keyboard key or mouse button, a choice of startup sounds, and control over which sound effects play.
- **Friends, Status & Game Overlay** — Add friends with simple friend links (DMs are friends-only, so no spam), see who's Active Now, show custom status notes and current games, and choose which activity others see (games, programs, both or nothing). The floating voice overlay can show over fullscreen games or over every app and window.
- **@Mentions & Better Messages** — Type `@` for suggestions of who to mention; mentions are highlighted and open that person's profile. Write multi-line messages (`Shift+Enter`), double-click to select a word, zoom into pictures, pin important messages, paste images with `Ctrl+V`, and enjoy link previews, color emoji, and full right-to-left (Arabic/Hebrew) text support.
- **Storage Controls & Private Backups** — Manage disk space, set auto-cleanup rules, export server archives in **Settings → Storage**, link another PC on the same Wi-Fi with a short code, and keep encrypted backups with a 24-word recovery phrase.
- **Automatic, Call-Safe Updates** — Updates download silently in the background, are cryptographically verified before installing, and never restart while you're in a call or screen share. A **What's new** window shows what changed after each update.

---

## Getting Started (Windows 11)

1. Download **`Velo-win-Setup.exe`** from the [Latest Release](../../releases/latest) and run it (installs for your user account — no admin rights needed).
2. **Windows SmartScreen (Beta builds):** Because Beta builds are not yet Authenticode-signed, Windows may show a SmartScreen prompt on first launch — click **More info → Run anyway**.
3. **Windows Firewall:** Click **Allow** for **Private** and **Public** networks if prompted so calls connect directly between friends for the lowest latency.
4. **Windows 11 N / KN users:** If screen sharing says Media Foundation is missing, install Windows' Media Feature Pack or open **Settings → General → Video Codecs** for one-click Cisco OpenH264 setup.

---

## Privacy & Verified Updates

- Messages, voice, and screen shares are **end-to-end encrypted** directly between participants.
- Every update from this repository is verified by Velo against a signed release manifest (`releases.win.json.sig`, Key ID `b816e1baece9c0c2`) and SHA-256 checksums before anything is installed.
- This public repository hosts **only compiled Windows releases and signed update feeds** (no source code — GitHub's auto-generated `Source code` archives only snapshot this README and logo).

---

## Feedback & Security

Developed by **Mahmoud Draidi**.

To report a bug or a security issue privately, contact [`@Mahmoud-Draidi`](https://github.com/Mahmoud-Draidi) on GitHub (please do not post invite links, keys, or security details publicly).
