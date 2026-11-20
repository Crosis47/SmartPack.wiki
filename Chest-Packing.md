# Chest Packing

Chest packing lets players pack configured materials from a placed chest inventory instead of only their own inventory.

## Configuration

```yml
chest_pack:
  enabled: true
  command: true
  smart_packer_item: true
```

| Setting | Behavior |
| --- | --- |
| `enabled` | Master switch for all chest inventory packing |
| `command` | Allows `/pack chest` in command mode |
| `smart_packer_item` | Enables the Smart Packer chest flow on both editions |

Players need `smartpack.use` and `smartpack.chest`.

## Command Mode

When `activation.mode` is `COMMAND`, players can pack a placed chest with:

```text
/pack chest
```

The player must be looking at a chest or trapped chest within their block interaction range. If no chest is targeted, SmartPack sends the configured `message.error.no_chest_target` message.

`/pack chest` follows the same pack recipe, validation, inventory safety, and exclusion logic as normal packing, but it targets the chest inventory.

<p align="center">
  <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/chest-pack-command-success.png">
    <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/chest-pack-command-success.png" alt="Chest inventory packed by the pack chest command with the packed result visible" width="820" title="Click to view full size">
  </a>
  <br><strong>Command chest packing</strong><br>
  `/pack chest` targets the chest the player is looking at and reports the packed result.
</p>

## Smart Packer Item Mode

### Java Edition

Open a chest and right-click the Smart Packer in your own inventory. SmartPack packs the open chest.

If no chest inventory is open, right-clicking the Smart Packer packs the player inventory as usual.

<p align="center">
  <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/smart-packer-chest-success.png">
    <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/smart-packer-chest-success.png" alt="Smart Packer item packing an open chest inventory with the tooltip and packed result visible" width="820" title="Click to view full size">
  </a>
  <br><strong>Smart Packer chest packing on Java Edition</strong><br>
  The same item interaction packs an open chest instead of the player inventory.
</p>

### Bedrock Edition

1. Hold the Smart Packer in your main hand and use it on a block to open its actions.
2. Select **Pack Chest**.
3. Within 15 seconds, use the held item on the chest you want to pack.

The chest must open for you. A lock, obstruction, or protection plugin that prevents the chest from opening also prevents this Bedrock item action from changing its contents. If the selection expires, open the SmartPacker actions and choose **Pack Chest** again.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/Crosis47/SmartPack/images/bedrock-packed-chest.jpg">
    <img src="https://raw.githubusercontent.com/wiki/Crosis47/SmartPack/images/bedrock-packed-chest.jpg" alt="Bedrock chest containing two packed copper blocks, with the Smart Packer in the player's hotbar" width="820" title="Click to view full size">
  </a>
  <br><strong>Packed copper blocks in an open Bedrock chest</strong>
</p>

## Feedback

Chest packing uses a chest-specific no-materials message:

```yml
message:
  error:
    chest_nothing_to_pack: "Chest does not have any valid materials to pack."
```

This makes it clear that the chest inventory was checked, not the player's inventory.

<table>
  <tr>
    <td width="50%">
      <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/chest-pack-no-target.png">
        <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/chest-pack-no-target.png" alt="Pack chest command warning when the player is not looking at a chest within interaction range" width="100%" title="Click to view full size">
      </a>
      <br><strong>No chest targeted</strong><br>
      Command mode explains when no valid chest is within interaction range.
    </td>
    <td width="50%">
      <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/chest-pack-no-materials.png">
        <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/chest-pack-no-materials.png" alt="Chest-specific no valid materials to pack message" width="100%" title="Click to view full size">
      </a>
      <br><strong>No chest materials</strong><br>
      Chest-specific feedback makes the checked inventory clear.
    </td>
  </tr>
</table>

<details>
  <summary>View larger chest feedback screenshots</summary>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/chest-pack-no-target.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/chest-pack-no-target.png" alt="Pack chest command warning when the player is not looking at a chest within interaction range" width="100%">
    </a>
    <br><strong>No chest targeted</strong>
  </p>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/chest-pack-no-materials.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/chest-pack-no-materials.png" alt="Chest-specific no valid materials to pack message" width="100%">
    </a>
    <br><strong>No chest materials</strong>
  </p>

</details>

## Cooldowns

If Smart Packer cooldown mode is enabled, chest packing through the Smart Packer item starts and respects the same per-player cooldown as player-inventory packing.

`/pack chest` in command mode is not a Smart Packer item use, so it does not use the Smart Packer item cooldown.
