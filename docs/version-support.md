# Version Support

Current server-plugin release: `1.1.2`.

## Server Compatibility

| Component | Supported range |
| --- | --- |
| Paper | `1.21.7`–`26.4.1` (and compatible newer builds) |
| Java | `21` (`1.21.x`), `25` (`26.x`) |
| Resource-pack format | Up to `104` (Minecraft `26.4` / `26.4.1`) |
| Purpur | Expected on compatible Paper API builds; Paper is the tested target |
| Spigot | Not supported |

The plugin declares `api-version: 1.21.7`, so older servers reject it at startup.

## Client Compatibility

Vanilla players only need a Minecraft version compatible with the server and the generated resource pack.

Players using the optional [Client Mod](client-mod.md) need the matching Fabric build for their Minecraft version and Java runtime:

| Client Mod JAR | Minecraft range | Java | Protocol |
| --- | --- | --- | --- |
| `ProximityRadioClient-1.21-1.1.0.jar` | `1.21.7`–`1.21.11` | `21` | `4` |
| `ProximityRadioClient-26.1-26.4-1.1.1.jar` | `26.1`–`26.4.1` | `25` | `4` |

Incompatible client builds are ignored and safely fall back to vanilla resource-pack playback.

## Updating the Plugin

1. Back up `plugins/ProximityRadioFree/`.
2. Stop the server.
3. Replace the plugin JAR (and update Paper or Java if needed).
4. Start the server and check the console for errors.
5. Run `/radio zip`.
6. Run `/radio reload`.
7. Test playback on a vanilla client, and on a modded client if you allow the mod.
