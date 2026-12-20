# Tracks and Resource Pack

Run `/radio zip` whenever you change files in `tracks/`. The command scans source audio, converts non-OGG files, reads track metadata, updates `tracks.yml`, and builds `resourcepack.zip`.

## Limits

- Up to **12** tracks in `tracks/`.
- Maximum length of **6 minutes** per track.

## Supported Source Formats

```yaml
audio:
  supported-input-formats: [ogg, mp3, wav, flac, m4a, aac, opus, wma, aiff, aif]
```

OGG Vorbis files are copied and inspected directly. Other formats are converted to OGG using FFmpeg.

## Track IDs and Metadata

Filenames are normalized into lowercase track IDs:

| Source file | Track ID |
| --- | --- |
| `Lobby Theme.ogg` | `lobby_theme` |
| `DJ-Test #2.mp3` | `dj_test_2` |
| `Café.wav` | `cafe` |

Embedded title and artist tags are used when present; otherwise the original filename becomes the title. Duplicate normalized IDs receive numeric suffixes. Manage tracks through `tracks/` and `/radio zip` rather than adding entries directly to `tracks.yml`.

## Conversion Settings

```yaml
audio:
  channels: 1
  sample-rate: 44100
  vorbis-quality: 5
  cache-converted-audio: true
```

- `channels: 1` outputs mono audio, recommended for positional playback.
- `sample-rate: 44100` matches supported Minecraft versions.
- `vorbis-quality` accepts `0`–`10`; higher values improve quality and increase ZIP size.
- `cache-converted-audio` reuses converted OGG files when the source file has not changed.

## FFmpeg and FFprobe

When non-OGG files need conversion, the plugin checks `PATH` and common system paths. If neither tool is found, it downloads the matching Windows x64, Linux x64, or Linux ARM64 build into `plugins/ProximityRadioFree/tools/`.

If your host blocks automatic downloads:

1. Download FFmpeg and FFprobe from [ffmpeg.org](https://ffmpeg.org/download.html).
2. Place both binaries in `plugins/ProximityRadioFree/tools/`.
3. On Linux, mark both files executable.
4. Run `/radio zip` again.

OGG-only libraries do not need FFmpeg or FFprobe.

Rebuild with `/radio zip` after adding, replacing, renaming, or removing tracks, or after changing a tier's maximum sound distance.

## Hosting Modes

### External

`EXTERNAL` is the default. Host `resourcepack.zip` at a direct HTTP or HTTPS link:

```yaml
resource-pack:
  hosting-mode: EXTERNAL
  external:
    url: "https://cdn.example.com/resourcepack.zip"
```

Web preview pages, cloud-drive viewer links, or permission-gated downloads do not work. The URL must return the ZIP bytes directly.

### Built-in

```yaml
resource-pack:
  hosting-mode: BUILTIN
  builtin:
    port: 8123
    public-url: "https://radio.example.com/resourcepack.zip"
```

The plugin binds to `port` and sends `public-url` to players. It cannot detect your public IP, domain, firewall rules, reverse proxy, or NAT setup.

!!! warning "Local addresses"
    `127.0.0.1` only works when the Minecraft client runs on the same machine as the server.

## Required Pack Behavior

```yaml
resource-pack:
  required: true
  required-kick-delay-seconds: 20
  send-on-join: true
  join-delay-ticks: 20
  notify-on-load: false
  build-progress-notification-interval-seconds: 15
```

- `build-progress-notification-interval-seconds` controls how often `/radio zip` posts progress updates in chat (`1`–`3600` seconds).
- Vanilla playback waits until Minecraft reports that the pack loaded.
- When `required: true`, decline or download failure disconnects the player after `required-kick-delay-seconds`.
- When ItemsAdder owns pack delivery, ItemsAdder handles prompts, resending, and decline/failure kicks. See [ItemsAdder Hosting](itemsadder-hosting.md).
