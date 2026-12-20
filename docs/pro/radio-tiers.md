# Radio Tiers

Tier files live in `plugins/ProximityRadioPro/radios/` and define item appearance, access rules, playback controls, sound curves, holograms, particles, protection, and crafting recipes.

## Bundled Tiers

- `default-radio.yml` — owner and trusted-player radio (`32.0`-block default range, `allow-connect: true`).
- `admin-radio.yml` — administrator-controlled radio (`48.0`-block default range, `allow-connect: false`).

## Creating a Custom Tier

```text
/radio tier create event-stage
```

This creates `plugins/ProximityRadioPro/radios/event-stage.yml` from the default template. Edit the file and apply changes:

```text
/radio reload
```

Tier IDs must start with a lowercase letter or digit and may contain lowercase letters, digits, hyphens, and underscores (up to 64 characters).

## Identity and Texture

```yaml
id: default-radio
display-name: "<gradient:#ff4fd8:#36cfff>Default Radio</gradient>"

head:
  texture-type: BASE64
  texture: ""
```

`texture-type` accepts `BASE64` or `URL` (direct `textures.minecraft.net` URL). Leave `texture` empty to use the built-in radio texture.

## Access

```yaml
access:
  place-permission: "proximityradio.use"
  control-permission: "proximityradio.use"
  control: TRUSTED_PLAYERS
  break-owner-only: true
  allow-connect: true
```

- `control` accepts `ADMIN_ONLY`, `TRUSTED_PLAYERS`, or `ALL`. `proximityradio.admin.break` always bypasses `break-owner-only`.
- `allow-connect` lets an owner merge same-tier radios with `/radio connect`. Existing tier files without this key default to `false`. `proximityradio.admin.connect` bypasses ownership and `allow-connect`, but not the same-tier check. See [Connected Radios](connected-radios.md).

## Playback

```yaml
playback:
  enabled-on-place: false
  disable-on-server-restart: true
  allow-loop: true
  allow-shuffle: true
  allow-skip: true
  allow-previous: true
  allow-pause: true
  allow-seek-with-client-mod: true
  pause-when-empty: false
  empty-check-radius: 32.0
  allowed-tracks: ["*"]
  vanilla-join-behavior: WAIT_FOR_SYNC
  desynchronization-alert: true
  synchronization-alert: true
```

- `desynchronization-alert` controls chat alerts when a vanilla listener falls out of sync with the server timeline.
- `synchronization-alert` controls chat alerts when playback reaches a shared sync point again.
- Both default to `true`, including on existing tier files where the keys are omitted, and can be muted per player via `/radio desyncalert` and `/radio syncalert`.
- Use explicit track IDs instead of `"*"` to restrict a tier to selected tracks:

```yaml
allowed-tracks: [lobby_theme, town_news, night_ambience]
```

## Sound

```yaml
sound:
  proximity: true
  directional-audio: true
  max-distance: 32.0
  allow-distance-change: true
  minimum-distance: 4.0
  falloff: LINEAR
  default-volume: 60
  minimum-volume: 0
  maximum-volume: 100
  allow-global-volume-change: true
  allow-private-volume-change: true
  default-private-volume: 40
  minimum-private-volume: 0
  maximum-private-volume: 100
```

Shared volume is stored per placed radio, personal volume is stored globally per player, and hearing distance is stored per placed radio.

## Hologram and Action Bar

```yaml
hologram:
  enabled: true
  height: 1.05
  view-distance: 40.0
  update-interval-ticks: 20
  scale: 0.75
  line-width: 360
  background-color: "#900B0C18"
  shadow: true
  see-through: false
  lines:
    - "<gradient:#ff4fd8:#36cfff><bold>{radio_name}</bold></gradient>"
    - "<aqua><bold>{track}</bold></aqua> <white>{elapsed}/{duration}</white>"
    - "<gray>Next:</gray> <light_purple>{next_track}</light_purple>"

action-bar:
  enabled: true
```

Available hologram placeholders:

```text
{radio_name} {tier} {state} {track} {artist}
{elapsed} {duration} {remaining} {next_track}
{volume} {listeners} {next_sync} {desynchronized}
{loop} {shuffle}
```

## Grief Prevention and Particles

```yaml
grief-prevention:
  protect-from-pistons: true
  protect-from-explosions: true
  protect-from-entity-block-changes: true

particles:
  enabled: true
  interval-ticks: 10
  view-distance: 32.0
  ambient-area:
    enabled: false
    interval-ticks: 40
    radius: 6.0
    particles-per-burst: 3
```

Protection also covers the supporting block under a floor or wall radio.

## Crafting Recipe

```yaml
crafting:
  enabled: false
  ingredients:
    1: "minecraft:iron_ingot"
    2: "minecraft:copper_ingot"
    3: ""
    4: "minecraft:note_block"
    5: "itemsadder:myitems:radio_core"
    6: "minecraft:amethyst_shard"
    7: ""
    8: "minecraft:redstone"
    9: ""
```

Slots match a 3×3 crafting grid:

```text
1 2 3
4 5 6
7 8 9
```

Supported prefixes are `minecraft:` and `itemsadder:` / `ia:`. Custom ingredients use exact item matching.
