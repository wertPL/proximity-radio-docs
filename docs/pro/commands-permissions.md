# Commands and Permissions

The base command is `/radio`, with alias `/pradio`.

## Player Commands

| Command | Purpose |
| --- | --- |
| `/radio help` | Show available commands. |
| `/radio mute [on\|off]` | Mute or unmute all radios for yourself. |
| `/radio streamermode [on\|off]` | Alias for personal mute. |
| `/radio desyncalert <on\|off>` | Toggle your desynchronization chat alerts. |
| `/radio syncalert <on\|off>` | Toggle your synchronization chat alerts. |
| `/radio volume <0-100>` | Set your global personal radio volume. |
| `/radio info` | Show details about the nearest radio. |
| `/radio status` | Show mute, client mod, nearby-radio, and playback status. |
| `/radio mod` | Show the optional client mod link. |
| `/radio track list [page]` | List tracks allowed on the nearby radio. |
| `/radio track play <id>` | Select a track if you can control the nearby radio. |
| `/radio trust <radio-id> list` | List trusted players for an owned radio. |
| `/radio trust <radio-id> add <player>` | Trust a player on an owned radio. |
| `/radio trust <radio-id> remove <player>` | Remove trust from an owned radio. |
| `/radio connect <source-id> <target-id>` | Merge two owned same-tier radios when the tier enables `access.allow-connect`. |
| `/radio queue list` | Show the nearby radio queue. |
| `/radio queue add <track>` | Add a track to the queue. |
| `/radio queue clear` | Clear the queue. |

## Administrator Commands

| Command | Purpose | Permission |
| --- | --- | --- |
| `/radio give <player> <tier> [amount]` | Give radio items. | `proximityradio.admin.give` |
| `/radio reload` | Reload config, tiers, tracks, and integrations. | `proximityradio.admin.reload` |
| `/radio zip` | Scan audio and build the resource pack. | `proximityradio.admin.zip` |
| `/radio force <all\|player>` | Resend the pack, or show the `/iatexture` command when ItemsAdder owns delivery. | `proximityradio.admin.force` |
| `/radio tier list` | List loaded radio tiers. | `proximityradio.admin.tier` |
| `/radio tier create <id>` | Create a custom radio tier file. | `proximityradio.admin.tier` |
| `/radio connect <source-id> <target-id>` | Connect any two same-tier radios regardless of ownership and `allow-connect`. | `proximityradio.admin.connect` |
| `/radio diagnose` | Show server, integration, tool, pack, and URL diagnostics. | `proximityradio.admin.diagnose` |
| `/radio license` | Display BuiltByBit license notice information. | `proximityradio.admin` |

## Permissions

| Permission | Default | Meaning |
| --- | --- | --- |
| `proximityradio.use` | Everyone | Place and use radios when tier rules allow it. |
| `proximityradio.command.mute` | Everyone | Use `/radio mute` and `/radio streamermode`. |
| `proximityradio.command.volume` | Everyone | Change personal listener volume. |
| `proximityradio.admin` | Operators | Grants all administrative child permissions and bypasses. |
| `proximityradio.admin.give` | Operators | Give radio items. |
| `proximityradio.admin.reload` | Operators | Reload configuration. |
| `proximityradio.admin.zip` | Operators | Build the resource pack. |
| `proximityradio.admin.force` | Operators | Force pack delivery or get the delegated ItemsAdder resend command. |
| `proximityradio.admin.tier` | Operators | List and create radio tiers. |
| `proximityradio.admin.diagnose` | Operators | View diagnostics. |
| `proximityradio.admin.break` | Operators | Bypass ownership and WorldGuard checks when breaking radios. |
| `proximityradio.admin.control` | Operators | Control administrator-restricted radios. |
| `proximityradio.admin.connect` | Operators | Connect same-tier radios regardless of ownership and `allow-connect`. |

Grant individual `proximityradio.admin.*` nodes for staff ranks when you want to separate control, connect, and break access.

## Console Usage

`zip`, `reload`, `force`, `tier`, `connect`, `give`, `diagnose`, and `license` can be run from the console. Player-context commands require an in-game player.

See [Connected Radios](connected-radios.md) for source/target behavior and controller failover rules.
