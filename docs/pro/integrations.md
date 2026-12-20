# Integrations

All integrations are optional. Proximity Radio starts normally without them and hooks in only when the plugin is installed.

## WorldGuard

```yaml
integrations:
  worldguard:
    enabled: true
    admin-bypass: true
```

In addition to standard build checks, Proximity Radio registers three state flags:

```text
proximity-radio-place: allow|deny
proximity-radio-use: allow|deny
proximity-radio-break: allow|deny
```

Example region commands:

```text
/rg flag spawn proximity-radio-place deny
/rg flag spawn proximity-radio-use allow
/rg flag spawn proximity-radio-break deny
```

With `admin-bypass: true`, players holding `proximityradio.admin` bypass these checks.

## PlaceholderAPI

```yaml
integrations:
  placeholderapi:
    enabled: true
```

Identifier: `proximityradio`

| Placeholder | Value |
| --- | --- |
| `%proximityradio_modded%` | `true` when the player has a compatible client mod. |
| `%proximityradio_nearby%` | `true` when a radio is in range. |
| `%proximityradio_radio_id%` | UUID of the nearest logical radio (connected speakers return the same controller UUID). |
| `%proximityradio_tier%` | Tier ID. |
| `%proximityradio_state%` | `PLAYING` or `STOPPED`. |
| `%proximityradio_track%` | Current track title. |
| `%proximityradio_artist%` | Current track artist. |
| `%proximityradio_elapsed%` | Formatted elapsed time. |
| `%proximityradio_duration%` | Formatted track duration. |
| `%proximityradio_remaining%` | Formatted remaining time. |
| `%proximityradio_listeners%` | Number of nearby listeners. |
| `%proximityradio_volume%` | Shared radio volume. |
| `%proximityradio_private_volume%` | Player's personal volume. |
| `%proximityradio_loop%` | Loop state. |
| `%proximityradio_shuffle%` | Shuffle state. |

Except for `modded` and `nearby`, values are empty when no radio is in range.

## ItemsAdder

```yaml
integrations:
  itemsadder:
    merge-resource-pack: true
    delegate-resource-pack-delivery: true
    run-iazip-after-radio-zip: false
```

On first configuration generation, the first two keys default to `true` when ItemsAdder is detected; `run-iazip-after-radio-zip` always defaults to `false`.

- `merge-resource-pack` exports `assets/proximityradio` to `plugins/ItemsAdder/contents/proximityradio/resourcepack/assets/proximityradio/` when `/radio zip` runs.
- `delegate-resource-pack-delivery` stops Proximity Radio from sending a second pack and makes it wait for ItemsAdder's pack status.
- `run-iazip-after-radio-zip` controls whether `/iazip` runs automatically after exporting.

When both merge and delegation are active, Proximity Radio reads the active combined-pack URL from the ItemsAdder API for the optional client mod, falling back to `config.yml` hosting settings only if ItemsAdder has no valid URL yet. See [ItemsAdder Hosting](itemsadder-hosting.md) for the complete setup.

## Custom Crafting Items

Tier recipes support:

- `minecraft:`
- `itemsadder:` / `ia:`

Custom-item ingredients use exact matching; a plain item with the same base material will not match.
