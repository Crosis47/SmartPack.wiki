<p align="center">
  <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/branding/smartpack-hero.png" alt="SmartPack branding banner" width="900">
</p>

# SmartPack Wiki

**Pack more. Carry less. Play smarter.**

SmartPack is a Paper plugin for fast, safe Minecraft inventory compression with `/pack`. It packs configured materials directly from a player's inventory, turning loose resources into compact storage blocks without manual crafting loops.

SmartPack is designed for storage-style conversions such as nuggets to ingots, ingots to blocks, redstone to redstone blocks, resin clumps to resin blocks, wheat to hay blocks, and other server-configured recipes.

<p align="center">
  <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/branding/smartpack-features.png" alt="SmartPack feature summary" width="900">
</p>

## Quick Links

- [[Installation]]
- [[Bedrock Setup and Controls|Bedrock-Setup-and-Controls]]
- [[Commands and Permissions|Commands-and-Permissions]]
- [[Configuration]]
- [[Activation Modes|Activation-Modes]]
- [[Chest Packing|Chest-Packing]]
- [[Auto-Pack]]
- [[Player Exclusions|Player-Exclusions]]
- [[Recipe Configuration|Recipe-Configuration]]
- [[Crafting Table Requirements|Crafting-Table-Requirements]]
- [[Safety and Validation|Safety-and-Validation]]
- [[Troubleshooting]]
- [[Branding and Screenshots|Branding-and-Screenshots]]

## At A Glance

| Area | Details |
| --- | --- |
| Platform | Paper |
| Paper compatibility | `1.21.11`, `26.1.2`, and `26.3` verified with the same JAR |
| Server Java | `21+` for Paper `1.21.11`, `25+` for Paper `26.x` |
| Bedrock | Geyser-Spigot or Floodgate detection on the Paper backend |
| Main command | `/pack` |
| Player permission | `smartpack.use` |
| Auto-pack permission | `smartpack.auto` |
| Chest packing permission | `smartpack.chest` |
| Cooldown bypass permission | `smartpack.cooldown.bypass` |
| Reload permissions | `smartpack.use` and `smartpack.reload` |
| Config file | `plugins/SmartPack/config.yml` |
| Player data | `plugins/SmartPack/player-exclusions.db` |

## What SmartPack Does

- Packs materials using recipes defined in `config.yml`.
- Works directly from the player's inventory.
- Supports manual command activation with `/pack`.
- Supports an optional crafted Smart Packer item activation mode.
- Packs chest inventories through `/pack chest` or the Smart Packer item.
- Supports optional Smart Packer item cooldowns with live tooltip timers.
- Supports trigger-based auto-pack with actionbar feedback.
- Lets players skip materials through `/pack exclude`.
- Gives detected Bedrock players a SmartPacker action menu and an **Edit Mode** button for exclusions.
- Simulates inventory changes before applying them to prevent item loss.
- Reports inventory-full failures with slot estimates.
- Supports configurable crafting-table requirements.
- Warns about non-reversible recipes and can disable them automatically.
- Reloads configuration in game with `/pack reload`.

## Visual Tour

<table>
  <tr>
    <td width="50%">
      <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/manual-pack-iron-success.png">
        <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/manual-pack-iron-success.png" alt="Iron ingots packed into iron blocks with chat summary" width="100%" title="Click to view full size">
      </a>
      <br><strong>Fast inventory packing</strong><br>
      Large stacks compress directly from the player inventory, with chat summarizing the result.
    </td>
    <td width="50%">
      <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/manual-pack-gold-chain.png">
        <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/manual-pack-gold-chain.png" alt="Gold nuggets packed through ingots into gold blocks" width="100%" title="Click to view full size">
      </a>
      <br><strong>Multi-tier compression</strong><br>
      Tiered recipes can continue in one run, such as nuggets turning into blocks with leftovers preserved.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-menu-overview.png">
        <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-menu-overview.png" alt="SmartPack Exclusions menu showing configured inputs" width="100%" title="Click to view full size">
      </a>
      <br><strong>Player exclusions on Java Edition</strong><br>
      Players can skip specific configured inputs for one run or persistently.
    </td>
    <td width="50%">
      <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/inventory-full-summary.png">
        <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/inventory-full-summary.png" alt="Inventory full warning after attempting to pack redstone" width="100%" title="Click to view full size">
      </a>
      <br><strong>Inventory safety</strong><br>
      Blocked conversions leave inventories unchanged and explain how many extra slots are needed.
    </td>
  </tr>
</table>

<details>
  <summary>View larger visual tour screenshots</summary>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/manual-pack-iron-success.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/manual-pack-iron-success.png" alt="Iron ingots packed into iron blocks with chat summary" width="100%">
    </a>
    <br><strong>Fast inventory packing</strong>
  </p>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/manual-pack-gold-chain.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/manual-pack-gold-chain.png" alt="Gold nuggets packed through ingots into gold blocks" width="100%">
    </a>
    <br><strong>Multi-tier compression</strong>
  </p>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-menu-overview.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-menu-overview.png" alt="SmartPack Exclusions menu showing configured inputs" width="100%">
    </a>
    <br><strong>Java Edition exclusions overview</strong>
  </p>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/inventory-full-summary.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/inventory-full-summary.png" alt="Inventory full warning after attempting to pack redstone" width="100%">
    </a>
    <br><strong>Inventory safety warning</strong>
  </p>

</details>

## Project Background

SmartPack is a fork of the original MinecraftCondensePlugin by `rd156`. The current fork reworks the plugin around the SmartPack name, `/pack` command, `smartpack.*` permissions, player exclusions, chest packing, optional Smart Packer item mode, auto-pack, and a safer configurable packing flow.

## Source

- Repository: https://github.com/Crosis47/SmartPack
- License: GNU General Public License v3.0
