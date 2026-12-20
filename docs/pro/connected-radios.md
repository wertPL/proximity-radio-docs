# Connected Radios

Multiple placed radios can act as synchronized speakers controlled as one logical radio.

## Connect Two Radios

Each placed radio displays a five-character public ID to its owner inside the radio menu. Run:

```text
/radio connect <source-id> <target-id>
```

The source radio stops being independent and joins the target radio. Its old public ID and playback state are discarded, and it adopts the target radio's ID, owner, current track, timeline, queue, loop/shuffle state, trusted players, and shared volume.

The source remains a separate physical speaker with its own block location, hearing distance, hologram, particles, and positional audio source. If the source ID is already a connected group, all speakers in that group move into the target group.

## Owner Requirements

An owner can connect two radios when:

- the player owns both logical radios;
- both radios use the same tier;
- that tier has `access.allow-connect: true`.

```yaml
access:
  allow-connect: true
```

Custom and existing tier files default to `false` when `allow-connect` is absent. The bundled `default-radio.yml` enables owner connections; `admin-radio.yml` disables them.

## Administrator Override

`proximityradio.admin.connect` lets staff and the console connect any two same-tier radios regardless of ownership and `allow-connect`. It is included in `proximityradio.admin` by default.

The same-tier rule is always enforced so track lists, controls, and volume limits stay consistent across every speaker.

## Persistence and Removal

Connections are saved in `data/radios.yml` and restored across restarts. Invalid targets and cycles are cleaned up automatically during load.

Breaking a satellite removes only that physical speaker. Breaking the controlling target radio while other speakers remain automatically promotes one remaining speaker, preserving the group ID, owner, playback position, settings, and remaining links.

For modded listeners, the client mod shares decoded audio across all speakers in the group and compensates for loading time so automatic track transitions stay synchronized.
