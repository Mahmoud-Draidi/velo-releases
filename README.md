<p align="center">
  <img src="assets/velo_logo.svg" alt="Velo logo" width="140" height="140">
</p>

# Velo

**Private, peer-to-peer voice, screen sharing, and chat for Windows 11.**

Velo connects you directly to your friends' PCs with end-to-end encryption — no central servers storing your messages, no subscriptions, and no bloated browser shell.

---

## What You Can Do in Velo

- **Call Grid, Pop-Out & Mini Player** — Watch streams and see who's in voice inside a clean call grid, pop a stream out into its own window, fullscreen with auto-hiding controls, or keep watching in a docked mini player while browsing text channels.
- **Crystal-Clear Voice & DM Calls** — Hop into server voice channels or call a friend directly from DMs, with **DeepFilterNet** AI noise suppression (removes keyboards, fans, and background chatter), echo cancellation, push-to-talk, mic & master volume sliders, and per-friend volume controls.
- **Sharp Screen Sharing & App Audio** — Share your screen or a specific game/window with its sound included in sharp 1080p60 or 1440p60 quality, with independent stream volume control.
- **Friends, Status & Live Activity** — Add friends with simple friend links, see who's Active Now, set your status (Online, Away, Busy, Invisible) with custom status notes, and show what game or app you're using.
- **Built-in Game Overlay** — Floating transparent voice avatars right over fullscreen games with a speaking glow and quick incoming-call controls.
- **Rich Chat & Media** — Share encrypted images, enjoy link previews, modern color emoji, avatar cropping, and full right-to-left (Arabic/Hebrew) text support.
- **Storage Controls & Archive Export** — Check disk usage at a glance, set automatic cleanup age limits and per-server storage caps, and export server archives from **Settings → Storage**.
- **Multi-PC Linking & Private Backups** — Link another PC on the same Wi-Fi with a short code, and keep encrypted backups plus a 24-word recovery phrase.
- **Automatic, Call-Safe Updates** — Updates download silently in the background, are cryptographically verified before installing, and never restart while you're in a call or screen share.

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
