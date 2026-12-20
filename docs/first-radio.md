# First Radio

This guide uses the bundled `default-radio` tier.

## 1. Add a Music File

Copy an OGG Vorbis file into `tracks/`:

```text
plugins/ProximityRadioFree/tracks/lobby-theme.ogg
```

Using OGG for the first test avoids downloading FFmpeg. MP3, WAV, FLAC, M4A, AAC, Opus, WMA, AIFF, and AIF are converted automatically when `/radio zip` runs.

## 2. Build the Resource Pack

Run as an operator or from the console:

```text
/radio zip
```

This creates:

```text
plugins/ProximityRadioFree/resourcepack/resourcepack.zip
```

It also updates `tracks.yml`. Track IDs are normalized from filenames, so `lobby-theme.ogg` becomes `lobby_theme`.

## 3. Configure Hosting

Choose one hosting mode in `config.yml`.

!!! tip "Using ItemsAdder?"
    Skip standalone vanilla delivery and follow [ItemsAdder Hosting](itemsadder-hosting.md): `/radio zip` exports the radio sounds, `/iazip` builds the combined pack, and ItemsAdder sends it to players.

### External hosting

Upload `resourcepack.zip` to a host that returns the file directly, then set:

```yaml
resource-pack:
  hosting-mode: EXTERNAL
  external:
    url: "https://cdn.example.com/minecraft/resourcepack.zip"
```

### Built-in hosting

Let the plugin serve the ZIP and set the public address reachable by players:

```yaml
resource-pack:
  hosting-mode: BUILTIN
  builtin:
    port: 8123
    public-url: "https://radio.example.com/resourcepack.zip"
```

`port` is the local TCP port the plugin binds to. `public-url` is the address sent to players, which usually requires port forwarding or a reverse proxy.

Apply the configuration:

```text
/radio reload
```

## 4. Give and Place the Radio

```text
/radio give <player> default-radio 1
```

Place the radio head on a block, right-click it to open the control menu, pick `lobby_theme`, and press play.

## 5. Test Playback

Join with a vanilla client, accept the resource pack, and walk away from the radio to confirm distance attenuation.

!!! note "Required pack grace period"
    Without delegated ItemsAdder delivery, players who decline or fail to download a required pack have 20 seconds before being disconnected. Adjust `resource-pack.required-kick-delay-seconds` in `config.yml` if needed.

If you also want to test exact timestamp joining, seeking, pause, and resume, install the optional [Client Mod](client-mod.md).
