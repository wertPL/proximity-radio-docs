# Messages and UI

`plugins/ProximityRadioFree/messages.yml` stores player-facing chat messages, command feedback, action-bar text, and dialog labels. MiniMessage formatting is supported.

## Reloading Messages

1. Edit `plugins/ProximityRadioFree/messages.yml`.
2. Verify YAML indentation and quotation marks.
3. Run `/radio reload`.

## MiniMessage Example

```yaml
prefix: "<gradient:#57ed91:#c9ff72><bold>Proximity Radio</bold></gradient> <dark_gray>»</dark_gray> "
radio-placed: "<green>Placed <radio>.</green>"
action-bar-now-playing: "<green>♫</green> <white><track></white> <gray>by <artist></gray>"
```

Keep the original placeholders in each entry unless you intentionally want to remove that value.

## Alert and Sync Messages

- Command feedback for alert toggles uses `desync-alert-enabled`, `desync-alert-disabled`, `sync-alert-enabled`, `sync-alert-disabled`, `desync-alert-usage`, and `sync-alert-usage`.
- Synchronization chat alerts use the `vanilla-*` message entries. Disabling either category affects chat output only; radio-menu and action-bar synchronization status remain available.

## Resource Pack and ItemsAdder Messages

The pack prompt, load confirmation, and disconnect text live in `messages.yml`. The default 20-second grace period is configured in `config.yml` (`resource-pack.required-kick-delay-seconds`).

When ItemsAdder owns pack delivery, `zip-itemsadder-exported`, `zip-itemsadder-rebuild-started`, and `force-itemsadder-managed` control the admin notices shown after exporting or requesting a resend. ItemsAdder itself owns decline and failure kick messages.
