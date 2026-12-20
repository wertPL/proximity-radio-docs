# Proximity Radio Pro

Proximity Radio Pro lets you place physical radios in Minecraft and play custom music with distance-based volume, unlimited tracks and tiers, and synchronized multi-speaker groups. Vanilla players receive a generated resource pack and hear positional Minecraft sounds; players using the optional Fabric client mod also get exact timestamp joining, seeking, pause, and resume controls.

<div class="action-row">
  <a class="btn btn-primary" href="installation.md">Installation</a>
  <a class="btn btn-secondary" href="first-radio.md">First Radio</a>
  <a class="btn btn-secondary" href="commands-permissions.md">Command Reference</a>
</div>

## Quick Start

Drop one or more audio files into `plugins/ProximityRadioPro/tracks/`, build the resource pack, configure its public URL in `config.yml`, reload, and give yourself a radio:

```text
/radio zip
/radio reload
/radio give <player> default-radio 1
```

Place the radio head on a block, right-click it to open the menu, pick a track, and press play.

## Overview

| Component | How it works |
| --- | --- |
| [Tracks and Pack](audio-resource-pack.md) | Scans `tracks/` with no track count or duration limit, converts non-OGG formats with FFmpeg when needed, writes `tracks.yml`, and packages `resourcepack.zip`. |
| [ItemsAdder Hosting](itemsadder-hosting.md) | Exports the `proximityradio` sound namespace into ItemsAdder so one combined pack is built and delivered. |
| [Controls and Sync](controls-sync.md) | Native menu controls, access modes, `vanilla-join-behavior`, and persistent sync/desync chat alert toggles. |
| [Connected Radios](connected-radios.md) | Link multiple same-tier placed radios into one synchronized broadcast controlled from a single logical radio. |
| [Client Mod](client-mod.md) | Optional Fabric mod for `1.21.7–1.21.11` and `26.1–26.4.1` adding exact timestamp joining, seeking, pause, resume, and synchronized multi-speaker transitions. |
| [Radio Tiers](radio-tiers.md) | Create custom tiers with `/radio tier create <id>` to control permissions, sound, hologram, particles, protection, connections, and crafting. |
| [Integrations](integrations.md) | Optional WorldGuard flags, PlaceholderAPI placeholders, ItemsAdder pack merging, and exact custom crafting ingredients. |

## Data Layout

```text
plugins/ProximityRadioPro/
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
