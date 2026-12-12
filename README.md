# Seports for macOS

Find the project behind a busy TCP port, see what else shares its process, and open the right folder in your editor. Seports lives in the menu bar and works locally in English and Turkish.

**[Download Seports 3.0.0](https://github.com/scikrikci/seports-releases/releases/download/v3.0.0/Seports-3.0.0.dmg)** · [SHA-256](https://github.com/scikrikci/seports-releases/releases/download/v3.0.0/Seports-3.0.0.dmg.sha256) · [Release notes](https://github.com/scikrikci/seports-releases/releases/tag/v3.0.0) · [Privacy](PRIVACY.md)

> **Before installing** — This universal build runs on Apple silicon and Intel Macs with macOS 14 or later. It is ad hoc signed and has no Apple Developer ID signature or Apple notarization. macOS may block first launch. The checksum verifies file integrity only.

<p align="center">
  <img src="https://github.com/scikrikci/seports-releases/releases/download/v3.0.0/seports-conflict.png" width="46%" alt="Seports identifies Atlas Web as the owner of port 3000 and suggests port 3001">
  <img src="https://github.com/scikrikci/seports-releases/releases/download/v3.0.0/seports-insights.png" width="46%" alt="Insights highlights two similar Vite processes and high memory usage">
</p>

## What owns port 3000?

1. Paste an error such as `EADDRINUSE :::3000` into search. Seports finds the listener and suggests an available local port. Another app can claim it after the check.
2. Expand the row to see the project, startup command, CPU usage, memory and uptime. Group related services by Git root or Docker Compose project.
3. Inspect other ports owned by the same process before stopping it. Seports rechecks the target. Locked siblings block the action, and ambiguous Docker mappings stay read-only.

## Insights and shortcuts

| Shortcut | What you can do |
| --- | --- |
| ⌘I | Inspect possible duplicates, frequent owner changes, shared listeners and memory usage. |
| ⌘K | Open a project in an editor or choose **Ask** to filter by port, project, RAM, Docker, duplicates or recent openings. |
| ⌘F / ⌘R | Search or refresh the port list. |
| ⌘, | Configure optional notifications for new ports, closed ports or findings. |

Choose **Explain** to see what a listener may be doing. On eligible Macs running macOS 26 or later, Apple Intelligence can add an on-device explanation and interpret more questions. Local findings, built-in explanations and example filters work without it. Generated answers cannot stop services.

## Install

Download the DMG and its checksum into the same folder. Run `shasum -a 256 -c Seports-3.0.0.dmg.sha256` there and confirm the result is `OK`. Open the DMG, drag Seports to Applications and launch it from there. Look for its menu bar icon.

This repository hosts release builds and documentation. Application source is maintained privately. [All releases](https://github.com/scikrikci/seports-releases/releases)
