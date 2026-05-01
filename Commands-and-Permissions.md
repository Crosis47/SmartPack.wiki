# Commands and Permissions

SmartPack exposes one player-facing command, `/pack`, with subcommands for chest packing, exclusions, command-mode auto-pack, and config reloads.

## Commands

| Command | Description | Permission |
| --- | --- | --- |
| `/pack` | Pack configured materials the player is carrying | `smartpack.use` |
| `/pack chest` | Pack the chest the player is looking at in command mode | `smartpack.use` and `smartpack.chest` |
| `/pack exclude` | Open the player exclusion menu | `smartpack.use` |
| `/pack auto` | Toggle automatic packing for the player in command mode | `smartpack.use` and `smartpack.auto` |
| `/pack reload` | Reload plugin configuration | `smartpack.reload` |

`/pack`, `/pack chest`, `/pack exclude`, and `/pack auto` are player-only. `/pack auto` is tab-completed only in command mode. `/pack chest` is tab-completed only in command mode when chest packing is enabled. `/pack reload` can be run by any command sender with permission.

## Permissions

| Permission | Description | Default |
| --- | --- | --- |
| `smartpack.use` | Allows players to use SmartPack | `true` |
| `smartpack.auto` | Allows automatic packing when `auto_pack.enabled` is true | `false` |
| `smartpack.chest` | Allows packing chest inventories | `true` |
| `smartpack.cooldown.bypass` | Allows bypassing the Smart Packer item cooldown | `false` |
| `smartpack.reload` | Allows reloading the SmartPack config | `op` |

## Command Mode

When `activation.mode` is `COMMAND`, players use `/pack` directly. Crafting-table requirements under `requirements.*` apply in this mode.

Common flow:

```text
/pack
/pack chest
/pack exclude
/pack auto
```

## Smart Packer Item Mode

When `activation.mode` is `SMART_PACKER_ITEM`, players trigger packing by right-clicking a crafted Smart Packer item in their own inventory.

| Interaction | Behavior |
| --- | --- |
| Right-click Smart Packer | Pack the player inventory |
| Right-click Smart Packer while a chest inventory is open | Pack the chest inventory |
| Shift-right-click Smart Packer | Enable auto-pack for that player, if available |

In item mode, `/pack` is normally redirected to the item interaction. Admins can allow command use in item mode with:

```yml
activation:
  smart_packer_item:
    allow_command_with_item: true
```

When that setting is true, `/pack` works only if the player is carrying a Smart Packer.

Auto mode in Smart Packer item mode is enabled by shift-right-clicking the Smart Packer item when auto-pack is available. `/pack auto` is not offered in tab completion for this mode; if typed manually, it tells the player to use the Smart Packer item.

If Smart Packer cooldown mode is enabled, auto-pack is disabled and the Smart Packer item shows cooldown timing instead of auto-mode guidance. Players with `smartpack.cooldown.bypass` skip the item cooldown.

## Reload Behavior

`/pack reload` reloads `config.yml`, refreshes validation, refreshes the Smart Packer recipe, reloads persistent player settings from SQLite, and cleans up leftover Smart Packer items when command mode is active.

<p align="center">
  <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/reload-success.png">
    <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/reload-success.png" alt="SmartPack config reloaded confirmation message" width="820" title="Click to view full size">
  </a>
  <br><strong>Reload confirmation</strong><br>
  Successful reloads confirm that the active config was refreshed.
</p>
