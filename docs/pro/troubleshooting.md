# Troubleshooting

Start with:

```text
/radio diagnose
```

It reports Paper and Java versions, loaded tier and track counts, placed radios, FFmpeg/FFprobe locations, integrations, HTTP server status, pack file hash, size, URL, and readability.

## Players Do Not Receive the Pack

Without ItemsAdder delegation:

1. Confirm `resource-pack.send-on-join` is `true`, or run `/radio force <player>`.
2. Build the pack with `/radio zip`.
3. Replace the placeholder `example.com` URL.
4. Verify opening the URL in a browser downloads the ZIP directly.
5. Check that the SHA-1 and URL in `/radio diagnose` match the hosted file.
6. Ensure a proxy or CDN is not serving a cached older ZIP.

With ItemsAdder delegation:

1. Confirm `/radio diagnose` reports `ItemsAdder pack delivery: DELEGATED`.
2. Run `/radio zip` to export `assets/proximityradio` into ItemsAdder's `contents/proximityradio` folder.
3. Run `/iazip` after the latest `/radio zip`.
4. Confirm ItemsAdder is configured to apply its pack on join.
5. Run `/iatexture <player>` to resend the combined pack.
6. Verify the ItemsAdder self-host or external-host URL downloads the latest `generated.zip`.

See [ItemsAdder Hosting](itemsadder-hosting.md) for the full workflow.

## Players Are Disconnected Too Early

Increase `resource-pack.required-kick-delay-seconds` (default: `20`) if players have slow connections. Setting it to `0` disconnects immediately on refusal or failure.

When ItemsAdder owns delivery, this setting is ignored — configure ItemsAdder's `kick-player-on-decline` and `kick-player-on-fail` instead.

## ItemsAdder Works but Radio Sounds Are Missing

1. Run `/radio zip` before `/iazip`.
2. Verify `plugins/ItemsAdder/contents/proximityradio/resourcepack/assets/proximityradio/sounds.json` exists.
3. Confirm OGG files exist under `sounds/tracks/` inside the exported folder.
4. Run `/iazip`, then `/iatexture <player>`.
5. On external hosting, upload the newly generated ItemsAdder ZIP with a fresh URL.

If `/playsound proximityradio:track.<id> record <player>` works for a vanilla player but `/radio status` still shows `Listeners: 0` next to a playing radio, have the player reconnect after `/iazip` and `/iatexture all`.

## Built-in Server Works Only Locally

`127.0.0.1` only reaches the local computer. Set a public URL and open the configured TCP port through your firewall, NAT, host panel, or reverse proxy. This port is unrelated to Simple Voice Chat's UDP port.

## FFmpeg or FFprobe Failed

- OGG-only libraries do not need FFmpeg or FFprobe.
- Confirm both executables exist in `plugins/ProximityRadioPro/tools/` or on the server `PATH`.
- On Linux, make sure both binaries are executable.
- Check whether your host blocks downloaded binaries or child processes.
- Set `audio.cache-converted-audio: false` for one build when checking stale output.

## A Track Is Missing

- Confirm the file extension is listed in `audio.supported-input-formats`.
- Run `/radio zip`, not only `/radio reload`.
- Check the console for conversion errors.
- Check `playback.allowed-tracks` in the tier file.

## A Custom Tier Is Ignored

- Verify the filename, YAML indentation, unique `id`, and required sections.
- Tier IDs must start with a lowercase letter or digit and contain only lowercase letters, digits, `_`, and `-`.
- Run `/radio reload` and inspect the console.

## Vanilla Listener Joins Silently

The tier may use `WAIT_FOR_SYNC`. Because vanilla sounds cannot seek into the middle of a playing track, that listener waits for the next track start. Switch to `PLAY_FROM_START` or `RESTART_TRACK` if needed.

## Client Mod Is Not Detected

1. Confirm `client-mod.enabled: true`.
2. Make sure the installed mod matches the player's Minecraft version (`1.21.7–1.21.11` or `26.1–26.4.1`).
3. Reconnect fully; avoid plugin hot reloads.
4. Run `/radio status`.
5. Check the server console for protocol compatibility warnings.

## One Radio Affects Another

Rebuild the pack with `/radio zip` so each placed radio uses its own generated sound channel.

## YAML Reload Fails

- Use spaces, never tabs.
- Quote strings containing `:`, `#`, `{}`, or MiniMessage tags.
- Restore the last working file from backup or compare against defaults inside the plugin JAR.
