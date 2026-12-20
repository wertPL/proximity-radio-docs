# Main Configuration

`plugins/ProximityRadioFree/config.yml` controls scanning intervals, resource-pack delivery, audio conversion, client mod support, and optional integrations. Run `/radio reload` after editing.

## Listener and Hologram Tasks

```yaml
listener-scan-interval-ticks: 10
hologram-update-interval-ticks: 20
disabled-worlds: []
```

| Option | Meaning |
| --- | --- |
| `listener-scan-interval-ticks` | How often nearby listeners are recalculated (minimum: `2` ticks). |
| `hologram-update-interval-ticks` | Global maximum refresh rate for radio holograms (minimum: `5` ticks). |
| `disabled-worlds` | World names where radios cannot be placed or played. |

## Resource Pack

```yaml
resource-pack:
  required: true
  required-kick-delay-seconds: 20
  send-on-join: true
  join-delay-ticks: 20
  notify-on-load: false
  build-progress-notification-interval-seconds: 15
  hosting-mode: EXTERNAL
  builtin:
    port: 8123
    public-url: "http://127.0.0.1:8123/resourcepack.zip"
  external:
    url: "https://example.com/resourcepack.zip"
```

- `required` controls whether declining or failing to load the pack disconnects the player.
- `required-kick-delay-seconds` sets the grace period before disconnect (default: `20`).
- `send-on-join` offers the pack after login.
- `join-delay-ticks` delays sending the pack after join.
- `notify-on-load` sends a chat confirmation once the pack loads.
- `build-progress-notification-interval-seconds` controls how often `/radio zip` sends progress updates (`1`–`3600`).
- `hosting-mode` accepts `BUILTIN` or `EXTERNAL`.
- When ItemsAdder owns pack delivery, the client mod reads ItemsAdder's combined-pack URL automatically and these hosting fields act as a fallback.

See [Tracks and Pack](audio-resource-pack.md) for hosting details.

## Audio Conversion

```yaml
audio:
  supported-input-formats: [ogg, mp3, wav, flac, m4a, aac, opus, wma, aiff, aif]
  channels: 1
  sample-rate: 44100
  vorbis-quality: 5
  cache-converted-audio: true
```

Conversion settings apply to newly converted output files. To rebuild all tracks from scratch, temporarily set `cache-converted-audio: false` or stop the server and clear `cache/converted/`.

!!! warning
    Do not delete source files from `tracks/` or edit generated OGG files while `/radio zip` is running.

## Client Mod

```yaml
client-mod:
  enabled: true
```

Set to `false` to keep every player on vanilla resource-pack playback even if the mod is installed.

## Integrations

```yaml
integrations:
  itemsadder:
    merge-resource-pack: false
    delegate-resource-pack-delivery: false
    run-iazip-after-radio-zip: false
  worldguard:
    enabled: true
    admin-bypass: true
  placeholderapi:
    enabled: true
```

On first startup, the first two ItemsAdder options are automatically set to `true` when ItemsAdder is detected; `run-iazip-after-radio-zip` always defaults to `false`. See [ItemsAdder Hosting](itemsadder-hosting.md).

WorldGuard flags are registered during plugin load, so restart the server after installing WorldGuard.

## Debug Logging

```yaml
debug: false
```

Keep disabled during normal operation. Enable only when diagnosing playback or integration issues.

## Safe Reload Checklist

1. Back up modified files before major changes.
2. Use spaces in YAML, never tabs.
3. Run `/radio reload` and check the console for errors.
4. Run `/radio diagnose` if pack delivery or audio status is unclear.
5. Run `/radio zip` whenever tracks or tier sound ranges changed.
