# Proximity Radio

Proximity Radio lets you place physical radios in Minecraft and play custom music with distance-based volume. Vanilla players receive a generated resource pack and hear positional Minecraft sounds; players using the optional Fabric client mod also get exact timestamp joining, seeking, pause, and resume controls.

<div class="action-row">
  <a class="btn btn-primary" href="installation.md">Installation</a>
  <a class="btn btn-secondary" href="first-radio.md">First Radio</a>
  <a class="btn btn-secondary" href="commands-permissions.md">Command Reference</a>
</div>

## Quick Start

Drop one or more audio files into `plugins/ProximityRadioFree/tracks/`, build the resource pack, configure its public URL in `config.yml`, reload, and give yourself a radio:

```text
/radio zip
/radio reload
/radio give <player> default-radio 1
```

Place the radio head on a block, right-click it to open the menu, pick a track, and press play.

## Overview

| Component | How it works |
| --- | --- |
| [Tracks and Pack](audio-resource-pack.md) | Scans `tracks/`, converts non-OGG formats with FFmpeg when needed, writes `tracks.yml`, and packages `resourcepack.zip`. |
| [ItemsAdder Hosting](itemsadder-hosting.md) | Exports the `proximityradio` sound namespace into ItemsAdder so one combined pack is built and delivered. |
| [Controls and Sync](controls-sync.md) | Native menu controls, access modes, `vanilla-join-behavior`, and persistent sync/desync chat alert toggles. |
| [Client Mod](client-mod.md) | Optional Fabric mod for `1.21.7–1.21.11` and `26.1–26.4.1` adding exact timestamp joining, seeking, pause, and resume. |
| [Radio Tiers](radio-tiers.md) | Two bundled tiers (`default-radio.yml` and `admin-radio.yml`) controlling permissions, sound, hologram, particles, protection, and crafting. |
| [Integrations](integrations.md) | Optional WorldGuard flags, PlaceholderAPI placeholders, ItemsAdder pack merging, and exact custom crafting ingredients. |

## Edition Limits

- Two bundled radio tiers: `default-radio` and `admin-radio`.
- Up to 12 tracks in `tracks/`.
- Maximum track duration: 6 minutes.

## Data Layout

```text
plugins/ProximityRadioFree/
├── config.yml
├── messages.yml
├── tracks.yml
├── tracks/
├── radios/
│   ├── default-radio.yml
│   └── admin-radio.yml
├── resourcepack/
│   └── resourcepack.zip
├── cache/
├── tools/
└── data/
```
