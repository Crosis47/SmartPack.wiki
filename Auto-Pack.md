# Auto-Pack

Auto-pack lets permitted players automatically pack configured materials after supported gameplay triggers.

It is disabled by default:

```yml
auto_pack:
  enabled: false
```

## Requirements

Auto-pack runs only when all of these are true:

| Requirement | Details |
| --- | --- |
| Server enabled | `auto_pack.enabled: true` |
| Player preference enabled | `/pack auto` in command mode, shift-right-clicking a Smart Packer in item mode, or saved default |
| Permission | Player has `smartpack.use` and `smartpack.auto` |
| Mode allowed | Current activation mode is enabled under `auto_pack.modes.*` |
| Trigger enabled | The matching `auto_pack.triggers.*` setting is true |

## Player Toggle

In command mode, players can toggle their saved preference with:

```text
/pack auto
```

In Smart Packer item mode, players enable auto-pack by shift-right-clicking the Smart Packer item if item-mode auto-pack is available. `/pack auto` is hidden from tab completion in this mode and directs players back to the item if typed manually.

The preference is stored in `player-exclusions.db`.

<p align="center">
  <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/auto-pack-toggle-enabled.png">
    <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/auto-pack-toggle-enabled.png" alt="Auto-pack enabled message after toggling the player preference" width="820" title="Click to view full size">
  </a>
  <br><strong>Player auto-pack toggle</strong><br>
  Players get immediate feedback when their saved auto-pack preference changes.
</p>

## Default Preference

```yml
auto_pack:
  default_enabled: false
```

This controls a player's default preference before they manually change it. The server-wide `auto_pack.enabled` setting and permissions are still required.

## Triggers

```yml
auto_pack:
  triggers:
    pickup: true
    join: false
    crafting_table_place: true
    crafting_table_nearby: true
```

| Trigger | Behavior |
| --- | --- |
| `pickup` | Runs shortly after a player picks up an item entity |
| `join` | Runs shortly after a player joins |
| `crafting_table_place` | Runs after a player places a crafting table, when nearby crafting tables matter |
| `crafting_table_nearby` | Runs when a player enters the configured crafting-table range |

Crafting-table triggers apply only in `COMMAND` mode, only when `requirements.crafting_table_mode` is `NEARBY_ONLY` or `INVENTORY_OR_NEARBY`, and are skipped for `INVENTORY_OR_NEARBY` when the player already has a crafting table in inventory.

<table>
  <tr>
    <td width="50%">
      <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/auto-pack-pickup-actionbar-success.png">
        <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/auto-pack-pickup-actionbar-success.png" alt="Auto-pack pickup trigger compressing loose iron into ingots and nuggets" width="100%" title="Click to view full size">
      </a>
      <br><strong>Pickup trigger</strong><br>
      Automatic packing can react after items enter the player's inventory.
    </td>
    <td width="50%">
      <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/auto-pack-crafting-table-trigger.png">
        <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/auto-pack-crafting-table-trigger.png" alt="Auto-pack trigger packing redstone after crafting-table access is available" width="100%" title="Click to view full size">
      </a>
      <br><strong>Crafting-table trigger</strong><br>
      Requirement-aware triggers can run when crafting-table access becomes available.
    </td>
  </tr>
</table>

<details>
  <summary>View larger auto-pack trigger screenshots</summary>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/auto-pack-pickup-actionbar-success.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/auto-pack-pickup-actionbar-success.png" alt="Auto-pack pickup trigger compressing loose iron into ingots and nuggets" width="100%">
    </a>
    <br><strong>Pickup trigger</strong>
  </p>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/auto-pack-crafting-table-trigger.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/auto-pack-crafting-table-trigger.png" alt="Auto-pack trigger packing redstone after crafting-table access is available" width="100%">
    </a>
    <br><strong>Crafting-table trigger</strong>
  </p>

</details>

## Timing

```yml
auto_pack:
  cooldown_ticks: 10
  delay_ticks: 2
```

| Setting | Purpose |
| --- | --- |
| `cooldown_ticks` | Minimum time between automatic attempts for the same player |
| `delay_ticks` | Delay after a trigger before the pack attempt runs |

The short delay gives the server time to finish moving picked-up items into the player inventory.

## Mode Controls

```yml
auto_pack:
  modes:
    command: true
    smart_packer_item: false
```

In `COMMAND` mode, auto-pack follows the normal crafting-table requirements.

In `SMART_PACKER_ITEM` mode, auto-pack is disabled by default. If enabled, it follows item-mode behavior and can require the player to carry a Smart Packer:

```yml
auto_pack:
  smart_packer_item:
    require_item: true
```

## Feedback

Automatic packing uses actionbar feedback so it stays visible without filling chat.

```yml
auto_pack:
  feedback:
    success_actionbar: true
    inventory_full_actionbar: true
    inventory_full_cooldown_ticks: 100
```

Messages:

```yml
message:
  auto_pack:
    actionbar: "Packed into [items]."
    inventory_full_actionbar: "Pack blocked: need [slots] more slot(s)."
```

<p align="center">
  <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/auto-pack-inventory-full-actionbar.png">
    <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/auto-pack-inventory-full-actionbar.png" alt="Auto-pack inventory-full actionbar warning showing the number of slots needed" width="820" title="Click to view full size">
  </a>
  <br><strong>Inventory-full actionbar</strong><br>
  Failed automatic attempts can stay in the actionbar instead of filling chat.
</p>

<details>
  <summary>View larger inventory-full actionbar screenshot</summary>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/auto-pack-inventory-full-actionbar.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/auto-pack-inventory-full-actionbar.png" alt="Auto-pack inventory-full actionbar warning showing the number of slots needed" width="100%">
    </a>
    <br><strong>Inventory-full actionbar</strong>
  </p>

</details>

Auto-pack uses the same core conversion flow as manual packing, including recipe validation, player exclusions, inventory simulation, multi-tier chaining, and inventory-full checks.
