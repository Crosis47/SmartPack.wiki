# Commands and Permissions

SmartPack exposes one player-facing command, `/pack`, with subcommands for chest packing, exclusions, command-mode auto-pack, and config reloads.

## Commands

| Command | Description | Permission |
| --- | --- | --- |
| `/pack` | Pack configured materials the player is carrying | `smartpack.use` |
| `/pack chest` | Pack the chest the player is looking at in command mode | `smartpack.use` and `smartpack.chest` |
| `/pack exclude` | Open the player exclusion menu | `smartpack.use` |
| `/pack auto` | Toggle automatic packing for the player in command mode | `smartpack.use` and `smartpack.auto` |
| `/pack reload` | Reload plugin configuration | `smartpack.use` and `smartpack.reload` |

`/pack`, `/pack chest`, `/pack exclude`, and `/pack auto` are player-only. The console and players with the required permissions can use `/pack reload`.

Type `/pack` followed by a space to see available subcommands. Suggestions follow your permissions and the server settings. `chest` appears in command mode when `chest_pack.enabled` and `chest_pack.command` are both true. `auto` appears in command mode when auto-pack is available. Bedrock suggestions also require `command-suggestions: true` in Geyser.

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

When `activation.mode` is `SMART_PACKER_ITEM`, Java players right-click the item in their inventory. Bedrock players hold the item and use it on a block to open the SmartPacker actions. See [[Activation Modes|Activation-Modes]] for the controls on each edition.

In item mode, `/pack` is normally redirected to the item interaction. Admins can allow command use in item mode with:

```yml
activation:
  smart_packer_item:
    allow_command_with_item: true
```

When that setting is true, `/pack` works only if the player is carrying a Smart Packer.

In item mode, use the Smart Packer to toggle [[Auto-Pack]]. The `auto` and `chest` subcommands are available in command mode.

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
