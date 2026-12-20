# Installation

Proximity Radio Pro runs on Paper servers. Players can join with a normal Minecraft client; the Fabric client mod is optional.

## Requirements

| Component | Requirement |
| --- | --- |
| Server | Paper `1.21.7`–`26.4.1` (and compatible newer Paper builds) |
| Java | Java `21` on `1.21.x`, Java `25` on `26.x` |
| Client | Vanilla Minecraft, or optional Proximity Radio Client |
| Optional plugins | ItemsAdder, WorldGuard, PlaceholderAPI |

Purpur builds based on a compatible Paper API usually work, though Paper is the tested target. Spigot is not supported.

## Install Steps

1. Stop the server.
2. Place `ProximityRadioPro-1.1.2.jar` into `plugins/`.
3. Start the server once so default configuration and folders are generated.
4. Check the console for `Proximity Radio Pro enabled`.
5. Stop the server before editing initial settings.

!!! danger "Single edition per server"
    Do not run Proximity Radio Free and Proximity Radio Pro together; both register `/radio`.

## Data Folder

All files are stored in:

```text
plugins/ProximityRadioPro/
```

The `tracks/`, `radios/`, `resourcepack/`, `cache/`, `tools/`, and `data/` folders are created on startup.

## Moving from Free

1. Back up `plugins/ProximityRadioFree/` and stop the server.
2. Remove the Free JAR from `plugins/`.
3. Install `ProximityRadioPro-1.1.2.jar` and start once to generate `plugins/ProximityRadioPro/`.
4. Stop the server.
5. Copy your configuration, `tracks/`, and `data/` files from `plugins/ProximityRadioFree/` into `plugins/ProximityRadioPro/`.
6. Start the server, review the console, then run `/radio zip` and `/radio reload`.

## Optional Dependencies

Install any of these alongside Proximity Radio before enabling their integration:

- **WorldGuard** — build checks plus `proximity-radio-place`, `proximity-radio-use`, and `proximity-radio-break` flags.
- **PlaceholderAPI** — exposes `%proximityradio_*%` placeholders for nearby radios and playback state.
- **ItemsAdder** — supports exact custom crafting ingredients and combined resource-pack delivery. If ItemsAdder owns your pack delivery, continue to [ItemsAdder Hosting](itemsadder-hosting.md) after the first start.

## Next Step

Continue to [First Radio](first-radio.md) to add a track, build the pack, and place your first radio.
