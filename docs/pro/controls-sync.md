# Controls and Sync

The server tracks the playback state of every placed radio and delivers vanilla sounds or mod commands depending on what each listener supports.

## Radio Menu

Depending on tier settings and player permissions, the menu provides:

- play, pause, resume, and stop;
- previous and next track;
- direct track selection;
- loop and shuffle;
- queue management;
- shared radio volume;
- personal listener volume;
- hearing distance;
- accurate seeking for modded clients.

Tier files control which playback actions are enabled. See [Radio Tiers](radio-tiers.md).

## Access Modes

| Mode | Who can control the radio |
| --- | --- |
| `ADMIN_ONLY` | Players with `proximityradio.admin.control` |
| `TRUSTED_PLAYERS` | Radio owner plus players trusted for that radio |
| `ALL` | Anyone who passes the tier's `control-permission` |

Trusted-player radios have a five-character ID shown in the menu. Owners manage trust with `/radio trust <radio-id> list|add|remove`.

## Mixed Vanilla and Modded Listeners

Modded clients join an active track at the exact server timestamp. Vanilla resource-pack sounds always start from `0:00`, so each tier configures a fallback:

| `vanilla-join-behavior` | Behavior |
| --- | --- |
| `PLAY_FROM_START` | The entering vanilla player hears the track from the start until the next global change. |
| `RESTART_TRACK` | Restarts the current track for all listeners. |
| `WAIT_FOR_SYNC` | Keeps the entering vanilla player silent until the next full track start. |

## Shared Synchronization Points

Skipping, selecting another track, stopping, or starting a track from the beginning synchronizes both vanilla and modded listeners. Seeking only moves modded clients immediately; when vanilla listeners are nearby, the menu asks for confirmation first.

## Synchronization Chat Alerts

Vanilla listeners can receive two separate chat alert categories:

- desynchronization alerts when local playback no longer matches the server timeline;
- synchronization alerts when playback returns to a shared sync point.

Both default to enabled. Players can toggle their persistent global preference with:

```text
/radio desyncalert on|off
/radio syncalert on|off
```

Tiers can also control each category with `playback.desynchronization-alert` and `playback.synchronization-alert`. An alert is sent only when both the tier setting and the player's matching preference are enabled.

`/radio mute` and `/radio streamermode` temporarily suppress both chat alerts while muted without overwriting saved preferences. Menu status and action-bar displays remain unaffected.

## Positional Audio

```yaml
sound:
  proximity: true
  directional-audio: true
  max-distance: 32.0
  falloff: LINEAR
```

- `proximity` enables distance-based attenuation.
- `directional-audio` pans sound left/right based on direction to the radio.
- Set `directional-audio: false` to keep distance attenuation centered.
- `falloff` accepts `LINEAR`, `SMOOTH`, or `NONE`.

The client mod applies the configured falloff curve directly; vanilla playback follows Minecraft's built-in positional sound curve.

## Empty Areas and Restarts

- `pause-when-empty: true` pauses a radio when no players are inside `empty-check-radius`.
- `disable-on-server-restart: true` leaves radios stopped after restart; `false` restores playback state and position.
