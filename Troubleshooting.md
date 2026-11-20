# Troubleshooting

This page covers common SmartPack setup and player support issues.

## `/pack` Says Nothing Can Be Packed

Check:

- The player has materials listed under `pack:`.
- The material is not excluded in `/pack exclude`.
- The recipe was not disabled by reversible validation.
- The player satisfies the crafting-table requirement for that recipe.
- The configured input and output material names are valid.

<p align="center">
  <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/nothing-to-pack-message.png">
    <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/nothing-to-pack-message.png" alt="No valid materials to pack message" width="820" title="Click to view full size">
  </a>
</p>

## Chest Says Nothing Can Be Packed

If chest packing reports that the chest has no valid materials, check:

- The chest contains materials listed under `pack:`.
- The material is not excluded for that player.
- The recipe was not disabled by reversible validation.
- The configured input and output material names are valid.

Chest packing uses `message.error.chest_nothing_to_pack` so players can tell the chest inventory was checked.

## Player Lacks Permission

Permissions:

| Action | Required Permission |
| --- | --- |
| Use `/pack` | `smartpack.use` |
| Use `/pack chest` or Smart Packer chest packing | `smartpack.use` and `smartpack.chest` |
| Use `/pack auto` in command mode | `smartpack.use` and `smartpack.auto` |
| Bypass Smart Packer item cooldowns | `smartpack.cooldown.bypass` |
| Reload config | `smartpack.use` and `smartpack.reload` |

`smartpack.use` defaults to `true`, but permission plugins can override it.

## Crafting Table Required Message Appears

Check:

```yml
requirements:
  crafting_table_mode: NEARBY_ONLY
  crafting_table_range: 5
```

Depending on the mode, the player may need a crafting table in inventory, a placed crafting table nearby, or either one.

If only small recipes are expected to run without a table, check:

```yml
requirements:
  bypass_crafting_table_for_small_recipes: true
  small_recipe_bypass_max_ratio_in: 4
```

## Inventory Full Warning Appears

SmartPack leaves blocked conversions unchanged when output would not fit.

Ask the player to free the number of slots shown in the summary, or adjust:

```yml
inventory_full:
  include_nearby_pickups: true
  pickup_radius: 2.0
```

Nearby pickup estimates can make slot requirements look larger when loose items are already close to the player.

## Auto-Pack Does Not Run

Check all of these:

- `auto_pack.enabled` is true.
- The player has `smartpack.use`.
- The player has `smartpack.auto`.
- The player's preference is enabled. Use `/pack auto` in command mode, shift-right-click the item in Java item mode, or select **Enable Auto** from the Bedrock SmartPacker menu.
- The relevant trigger is enabled under `auto_pack.triggers.*`.
- The player is not still inside `auto_pack.cooldown_ticks`.
- Smart Packer cooldown mode is not enabled.

For Smart Packer item mode, also check:

```yml
auto_pack:
  smart_packer_item:
    require_item: true
```

If `require_item` is true, the player must carry a Smart Packer.

## Smart Packer Cooldown Never Shows Auto Mode

This is expected when cooldown mode is enabled:

```yml
activation:
  smart_packer_item:
    cooldown:
      enabled: true
```

Cooldown mode disables auto-pack and replaces the Smart Packer auto-mode tooltip lines with a live cooldown timer.

## `/pack chest` Does Not Find A Chest

Check:

- `activation.mode` is `COMMAND`.
- `chest_pack.enabled` is true.
- `chest_pack.command` is true.
- The player has `smartpack.chest`.
- The player is looking directly at a chest or trapped chest within block interaction range.

In `SMART_PACKER_ITEM` mode, use the [item-mode chest controls](Chest-Packing#smart-packer-item-mode) for your edition.

## Bedrock Controls or Suggestions Are Missing

- If the SmartPacker actions and the exclusion **Edit Mode** button are both missing, check that the Paper backend detects the session through Geyser-Spigot or Floodgate. For proxy setups, check the [Bedrock setup](Bedrock-Setup-and-Controls#server-setup).
- If an inventory menu opens instead of a native SmartPacker form, select the same actions in that menu. The inventory menu is the fallback when the server cannot send the form.
- If **Pack Chest** was selected but the chest did not pack, select it again and open the chest with the held SmartPacker within 15 seconds. Check that the chest can open normally and that item-mode chest packing and its permissions are enabled.
- If the commands work but suggestions are missing, check Geyser's `command-suggestions` setting and the [[Command requirements|Commands-and-Permissions]].

## Smart Packer Recipe Does Not Exist

The Smart Packer recipe is registered only when:

```yml
activation:
  mode: SMART_PACKER_ITEM
```

After changing activation mode, run `/pack reload`.

Also check that every recipe shape key has a valid material:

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

## `/pack` Is Blocked In Smart Packer Item Mode

This is expected when:

```yml
activation:
  smart_packer_item:
    allow_command_with_item: false
```

Set it to true if players should be able to use `/pack` while carrying a Smart Packer.

<p align="center">
  <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/smart-packer-required-message.png">
    <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/smart-packer-required-message.png" alt="Smart Packer required message when command use needs the item" width="820" title="Click to view full size">
  </a>
</p>

## Config Changes Did Not Apply

Run:

```text
/pack reload
```

<p align="center">
  <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/reload-success.png">
    <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/reload-success.png" alt="SmartPack config reloaded message after running pack reload" width="820" title="Click to view full size">
  </a>
</p>

Watch the server console for SmartPack config warnings after reload.

## Console Warns About Non-Reversible Recipes

SmartPack could not confirm that a configured pack recipe can be crafted back using the server's loaded recipes.

Options:

- Leave the warning enabled and allow the recipe.
- Add or fix the reverse recipe through server recipes or datapacks.
- Set `validation.disable_non_reversible_recipes: true` to block those inputs.
- Remove the recipe from `pack:`.
