# Optional Client Mod

[Proximity Radio Client](https://modrinth.com/mod/proximity-radio-client) is an optional Fabric mod. Players without it use standard vanilla resource-pack playback.

## Features

- Exact joining at the current track timestamp.
- Responsive seeking and synchronized position updates.
- Pause, resume, and stop controls without losing server state.
- Spatial and directional playback using configured falloff curves.
- Synchronized automatic track transitions across [Connected Radios](connected-radios.md).
- Automatic audio extraction from the server's resource-pack ZIP (or direct streaming in `BUILTIN` mode).
- Clean playback stop on disconnect.

The server remains authoritative for tracks, tiers, permissions, and playback state.

## Enable or Disable

```yaml
client-mod:
  enabled: true
```

When set to `false`, every player uses vanilla resource-pack playback even if the mod is installed.

## Supported Builds

| Client Mod JAR | Minecraft range | Java | Protocol |
| --- | --- | --- | --- |
| `ProximityRadioClient-1.21-1.1.1.jar` | `1.21.7`–`1.21.11` | `21` | `4` |
| `ProximityRadioClient-26.1-26.4-1.1.1.jar` | `26.1`–`26.4.1` | `25` | `4` |

Plugin `1.1.2` uses protocol `4`. Older incompatible client builds safely fall back to vanilla playback.

## Player Installation

1. Install Fabric Loader and Fabric API for the player's Minecraft version.
2. Put the matching Proximity Radio Client JAR into `.minecraft/mods/`.
3. Join the server.
4. Run `/radio status` to confirm client detection.

Players can also get the download link in-game with `/radio mod`.

## Resource-Pack Relationship

No separate audio host is required:

- In `EXTERNAL` mode, the mod downloads the configured standalone ZIP and extracts the track.
- In `BUILTIN` mode, the mod streams directly from `/audio/<track>.ogg`.
- When ItemsAdder owns pack delivery, the plugin passes the combined ItemsAdder ZIP URL through the ItemsAdder API and the mod extracts `assets/proximityradio` tracks from it. If ItemsAdder has no valid URL yet, the plugin falls back to its own configured host and logs a warning.

See [ItemsAdder Hosting](itemsadder-hosting.md) for the build order.

## Mixed Servers

Modded and vanilla players can listen to the same radio at the same time. Active track, loop, shuffle, queue, volume, and range stay shared. See [Controls and Sync](controls-sync.md) for `vanilla-join-behavior`.
