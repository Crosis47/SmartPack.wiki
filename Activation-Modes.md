# Activation Modes

SmartPack supports two activation modes:

| Mode | Primary Player Action |
| --- | --- |
| `COMMAND` | Run `/pack` |
| `SMART_PACKER_ITEM` | Use a crafted Smart Packer item with the controls for your edition |

Set the mode in `config.yml`:

```yml
activation:
  mode: COMMAND
```

Run `/pack reload` after changing activation mode.

## Command Mode

`COMMAND` is the default mode. Players pack materials with:

```text
/pack
```

In command mode:

- `requirements.*` crafting-table settings are enforced.
- Auto-pack follows command-mode crafting-table requirements.
- `/pack chest` can pack a chest the player is looking at, if `chest_pack.command` is enabled.
- Smart Packer items are cleaned up from online players on startup, reload, and player join.

## Smart Packer Item Mode

`SMART_PACKER_ITEM` registers a custom crafted item named **Smart Packer**. Its tooltip shows the controls for the player carrying it and the player's auto-mode status when available.

In Smart Packer item mode:

- `requirements.*` crafting-table checks are ignored.
- The Smart Packer item cannot be placed as a block.
- The Smart Packer recipe is registered only while item mode is active.
- The item has custom persistent data so ordinary crafting tables are not treated as Smart Packers.
- Item-mode chest packing requires `chest_pack.enabled` and `chest_pack.smart_packer_item`, plus chest packing permission.

### Java Edition

| Interaction | Behavior |
| --- | --- |
| Right-click Smart Packer in player inventory | Pack the player inventory |
| Right-click Smart Packer while a chest inventory is open | Pack the chest inventory |
| Shift-right-click Smart Packer in player inventory | Toggle auto-pack for that player, if available |

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/Crosis47/SmartPack/images/java-smartpacker-tooltip.jpg">
    <img src="https://raw.githubusercontent.com/wiki/Crosis47/SmartPack/images/java-smartpacker-tooltip.jpg" alt="Java inventory Smart Packer tooltip showing Auto mode: Enabled and shift-right-click to toggle" width="820" title="Click to view full size">
  </a>
  <br><strong>Java Smart Packer tooltip with auto mode enabled</strong>
</p>

### Bedrock Edition

1. Hold the crafted Smart Packer in your main hand and use it on a block.
2. Select **Pack Inventory** to pack your carried materials or **Pack Chest** to start the [chest flow](Chest-Packing#bedrock-edition).
3. Use **Enable Auto** or **Disable Auto** to change your preference when the server and your permissions allow it.

If the server cannot send the native form, the SmartPacker actions open in a chest-style menu. See [[Bedrock Setup and Controls|Bedrock-Setup-and-Controls]] for server setup.

## Smart Packer Cooldown Mode

Smart Packer item mode can require a cooldown between item uses:

```yml
activation:
  smart_packer_item:
    cooldown:
      enabled: true
      seconds: 10
```

When cooldown mode is enabled:

- Auto-pack is disabled.
- The Smart Packer tooltip no longer shows auto-mode guidance.
- The tooltip shows the remaining cooldown time and updates once per second.
- Players receive an ActionBar message when the Smart Packer is ready again.
- Players with `smartpack.cooldown.bypass` skip the cooldown.

Messages:

```yml
message:
  info:
    smart_packer_cooldown_active: "Smart Packer cooling down: [time]."
    smart_packer_cooldown_ready: "Smart Packer ready."
```

<table>
  <tr>
    <td width="50%">
      <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/smart-packer-cooldown-active-actionbar.png">
        <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/smart-packer-cooldown-active-actionbar.png" alt="Smart Packer tooltip showing an active cooldown timer with the cooling down ActionBar message" width="100%" title="Click to view full size">
      </a>
      <br><strong>Active cooldown</strong><br>
      The tooltip timer and ActionBar warning use the same cooldown state.
    </td>
    <td width="50%">
      <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/smart-packer-cooldown-ready-actionbar.png">
        <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/smart-packer-cooldown-ready-actionbar.png" alt="Smart Packer ready ActionBar message after the cooldown ends" width="100%" title="Click to view full size">
      </a>
      <br><strong>Ready again</strong><br>
      Players get a short ActionBar notice when the Smart Packer can be used again.
    </td>
  </tr>
</table>

<details>
  <summary>View larger Smart Packer cooldown screenshots</summary>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/smart-packer-cooldown-active-actionbar.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/smart-packer-cooldown-active-actionbar.png" alt="Smart Packer tooltip showing an active cooldown timer with the cooling down ActionBar message" width="100%">
    </a>
    <br><strong>Active cooldown</strong>
  </p>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/smart-packer-cooldown-ready-actionbar.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/smart-packer-cooldown-ready-actionbar.png" alt="Smart Packer ready ActionBar message after the cooldown ends" width="100%">
    </a>
    <br><strong>Ready again</strong>
  </p>

</details>

## Allowing `/pack` In Item Mode

By default, item mode requires item activation. Server owners can also allow `/pack` while the player is carrying a Smart Packer:

```yml
activation:
  smart_packer_item:
    allow_command_with_item: true
```

When enabled, `/pack` still requires the player to have a Smart Packer in their inventory.

<p align="center">
  <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/smart-packer-required-message.png">
    <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/smart-packer-required-message.png" alt="Error message requiring a Smart Packer item before using the command" width="820" title="Click to view full size">
  </a>
  <br><strong>Smart Packer required</strong><br>
  Command access in item mode can still require the crafted Smart Packer item.
</p>

## Smart Packer Recipe

The default recipe is:

```yml
activation:
  smart_packer_item:
    recipe:
      shape:
        - "IRI"
        - "RCR"
        - "IRI"
      ingredients:
        I: IRON_INGOT
        R: REDSTONE
        C: CRAFTING_TABLE
```

Recipe rows must be 1 to 3 characters wide, all rows must have the same width, and every non-space key in the shape must have a valid item material under `ingredients`.

<p align="center">
  <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/smart-packer-recipe.png">
    <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/smart-packer-recipe.png" alt="Smart Packer crafting recipe in the crafting table interface" width="640" title="Click to view full size">
  </a>
  <br><strong>Crafted Smart Packer item</strong><br>
  The configured recipe creates a named crafting table item with a glint.
</p>
