# Velo Releases

This repository only hosts **Velo** release builds for Windows. It contains no source code.

The Velo client checks this repository for updates. Each release channel has a feed,
`releases.<channel>.json`, plus a detached Ed25519 signature, `releases.<channel>.json.sig`.
Before downloading anything, the client verifies that signature against a release public key
built into the app and refuses any version older than the one installed. Someone who takes over
this repository therefore cannot push a malicious or downgraded update.

## Installing

Download the latest `Velo-win-Setup.exe` from [Releases](../../releases/latest) and run it.

## Reporting a security issue

Don't open a public issue. Contact the maintainer privately through their GitHub profile.
