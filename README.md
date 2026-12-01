<p align="center">
  <img src="assets/velo_logo.svg" alt="Velo logo" width="140" height="140">
</p>

# Velo Releases

Official Windows release installers and update feeds for **Velo** — a serverless, peer-to-peer native desktop voice & encrypted chat client (`iced` DX12 + `iroh` QUIC + Sonora AEC3/RNNoise/Opus + SQLCipher).

> **Note:** This public repository hosts **only compiled release builds and signed update feeds — no source code.**
> GitHub automatically appends `Source code (zip)` / `Source code (tar.gz)` links to every Release tag; those archives only snapshot this repository's `README.md` and logo SVGs.

---

## Installing (Windows 11 x64 — Milestone 1)

1. Download **`Velo-win-Setup.exe`** from the [Latest Release](../../releases/latest) and run it (per-user install, no administrator privileges required).
2. **SmartScreen prompt (one-time in Milestone 1):** Milestone 1 ships unsigned while circulating among friends before Authenticode signing is added. When Windows Defender SmartScreen prompts on first launch, click **More info → Run anyway**.
3. **Windows Firewall prompt:** Allow **Private** and **Public** networks if prompted so direct P2P UDP hole-punching can connect directly instead of falling back to a relay.
4. **Joining via `velo://invite/...`:** Clicking an invite link opens Velo's confirmation modal showing the guild name, issuer device ID, and bootstrap peers before joining.

---

## Signed Auto-Update Verification

Every Velo client checks this repository on startup and periodically in the background:

1. Fetches `releases.<channel>.json` and its detached Ed25519 signature `releases.<channel>.json.sig`.
2. Verifies the signature against the public key compiled into `velo.exe` and enforces a monotonic anti-rollback version floor before downloading anything:
   - **Key ID:** `b816e1baece9c0c2`
   - **Public Key (hex):** `b816e1baece9c0c20843ed18370e58e689b1af1da8b1f01c2efcc34cb717a43e`
3. Verifies every downloaded `.nupkg` against its SHA-256 digest in the signed feed, and never restarts during an active voice call or screen share.

---

## Reporting a Security Issue

Please do **not** open public GitHub issues with security details, keys, or invite tokens. Report vulnerabilities privately to `@Mahmoud-Draidi` via GitHub.