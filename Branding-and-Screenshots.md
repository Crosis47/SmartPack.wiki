# Branding and Screenshots

SmartPack includes ready-to-use branding and screenshot assets in the repository under `docs/branding` and `docs/screenshots`.

Use raw GitHub URLs when embedding these images in GitHub Wiki pages. Embedded screenshot images are clickable and open the full-size image; dense screenshot groups can also use collapsed larger views.

Base URL:

```text
https://raw.githubusercontent.com/Crosis47/SmartPack/master/
```

Example:

```html
<img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/branding/smartpack-hero.png" alt="SmartPack branding banner" width="900">
```

## Branding Assets

<table>
  <tr>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/branding/smartpack-hero.png" alt="SmartPack branding banner" width="100%">
      <br><code>docs/branding/smartpack-hero.png</code>
    </td>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/branding/smartpack-features.png" alt="SmartPack feature summary" width="100%">
      <br><code>docs/branding/smartpack-features.png</code>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/branding/smartpack-wordmark.png" alt="SmartPack wordmark" width="100%">
      <br><code>docs/branding/smartpack-wordmark.png</code>
    </td>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/branding/smartpack-icon-square.png" alt="SmartPack square icon" width="180">
      <br><code>docs/branding/smartpack-icon-square.png</code>
    </td>
  </tr>
</table>

Additional assets:

| File | Suggested Use |
| --- | --- |
| `docs/branding/smartpack-branding.png` | Full branding reference |
| `docs/branding/smartpack-mini-icon.png` | Optional tiny icon variant for constrained spaces |

## Screenshot Catalog

Screenshots in the main repository's `docs/screenshots/` directory show Java Edition. New Java and Bedrock captures live in this wiki's `images/` directory and use a [raw wiki image URL](https://raw.githubusercontent.com/wiki/Crosis47/SmartPack/images/bedrock-exclusions-permanent.jpg).

| File | Suggested Wiki Use |
| --- | --- |
| `docs/screenshots/manual-pack-iron-success.png` | Basic iron packing and manual success summary |
| `docs/screenshots/manual-pack-gold-chain.png` | Multi-tier gold nugget to block packing |
| `docs/screenshots/inventory-full-summary.png` | Manual inventory-full warning and slot summary |
| `docs/screenshots/smart-packer-recipe.png` | Smart Packer crafting recipe |
| `images/java-smartpacker-tooltip.jpg` | Current Java Smart Packer tooltip with auto mode enabled |
| `docs/screenshots/smart-packer-activation-success.png` | Earlier Java inventory packing result |
| `docs/screenshots/smart-packer-tooltip.png` | Earlier Java tooltip close-up. See [[Activation Modes|Activation-Modes]] for current controls. |
| `docs/screenshots/smart-packer-required-message.png` | Command-use item requirement message |
| `docs/screenshots/auto-pack-toggle-enabled.png` | Auto-pack preference toggle confirmation |
| `docs/screenshots/auto-pack-pickup-actionbar-success.png` | Pickup-triggered auto-pack actionbar success |
| `docs/screenshots/auto-pack-crafting-table-trigger.png` | Crafting-table-triggered auto-pack success |
| `docs/screenshots/auto-pack-inventory-full-actionbar.png` | Auto-pack inventory-full actionbar warning |
| `docs/screenshots/exclusions-menu-overview.png` | Java exclusion menu overview |
| `images/bedrock-smartpacker-actions.jpg` | Native Bedrock SmartPacker action form with auto mode enabled |
| `images/bedrock-packed-chest.jpg` | Packed copper blocks in the open Bedrock chest |
| `images/bedrock-smartpacker-tooltip.jpg` | Bedrock Smart Packer instructions and auto-mode status |
| `images/bedrock-exclusions-permanent.jpg` | Bedrock exclusion menu with the Permanent Edit Mode tooltip |
| `docs/screenshots/exclusions-tooltip-normal.png` | Normal exclusion menu item state |
| `docs/screenshots/exclusions-tooltip-next-run.png` | One-time next-run exclusion state |
| `docs/screenshots/exclusions-tooltip-persistent.png` | Persistent exclusion state |
| `docs/screenshots/exclusions-help-tooltip.png` | Exclusion help tooltip |
| `docs/screenshots/exclusions-controls-apply-cancel.png` | Apply and cancel controls |
| `docs/screenshots/exclusions-skipped-materials-message.png` | Skipped excluded material feedback |
| `docs/screenshots/crafting-table-required-failure.png` | Crafting table requirement failure |
| `docs/screenshots/crafting-table-nearby-success.png` | Nearby crafting table success |
| `docs/screenshots/nothing-to-pack-message.png` | No valid materials troubleshooting message |
| `docs/screenshots/reload-success.png` | Config reload success confirmation |
| `docs/screenshots/chest-pack-command-success.png` | `/pack chest` packing a targeted chest successfully |
| `docs/screenshots/chest-pack-no-target.png` | `/pack chest` feedback when no chest is within interaction range |
| `docs/screenshots/chest-pack-no-materials.png` | Chest-specific no valid materials message |
| `docs/screenshots/smart-packer-chest-success.png` | Smart Packer right-click packing an open chest inventory |
| `docs/screenshots/smart-packer-cooldown-active-actionbar.png` | Smart Packer tooltip timer and cooling-down ActionBar message |
| `docs/screenshots/smart-packer-cooldown-ready-actionbar.png` | ActionBar message when the Smart Packer cooldown finishes |
| `docs/screenshots/smart-packer-cooldown-tooltip.png` | Optional close-up of the Smart Packer cooldown tooltip |
| `docs/screenshots/auto-pack-cooldown-disabled-message.png` | Feedback when auto-pack is unavailable because cooldown mode is enabled |

## Recommended Image Placement

| Page | Assets |
| --- | --- |
| `Home` | `smartpack-hero.png`, `smartpack-features.png`, `manual-pack-iron-success.png`, `manual-pack-gold-chain.png`, `exclusions-menu-overview.png`, `inventory-full-summary.png` |
| `Activation Modes` | `java-smartpacker-tooltip.jpg`, `smart-packer-cooldown-active-actionbar.png`, `smart-packer-cooldown-ready-actionbar.png`, `smart-packer-required-message.png`, `smart-packer-recipe.png` |
| `Bedrock Setup and Controls` | `bedrock-smartpacker-actions.jpg` |
| `Chest Packing` | `bedrock-packed-chest.jpg`, `chest-pack-command-success.png`, `chest-pack-no-target.png`, `chest-pack-no-materials.png`, `smart-packer-chest-success.png` |
| `Auto-Pack` | `bedrock-smartpacker-tooltip.jpg`, `auto-pack-toggle-enabled.png`, `auto-pack-cooldown-disabled-message.png`, `auto-pack-pickup-actionbar-success.png`, `auto-pack-crafting-table-trigger.png`, `auto-pack-inventory-full-actionbar.png` |
| `Player Exclusions` | `bedrock-exclusions-permanent.jpg`, `exclusions-menu-overview.png`, `exclusions-tooltip-normal.png`, `exclusions-tooltip-next-run.png`, `exclusions-tooltip-persistent.png`, `exclusions-help-tooltip.png`, `exclusions-controls-apply-cancel.png`, `exclusions-skipped-materials-message.png` |
| `Crafting Table Requirements` | `crafting-table-required-failure.png`, `crafting-table-nearby-success.png` |
| `Recipe Configuration` | `manual-pack-gold-chain.png` |
| `Safety and Validation` | `inventory-full-summary.png`, `auto-pack-inventory-full-actionbar.png` |
| `Commands and Permissions` | `reload-success.png` |
| `Troubleshooting` | `nothing-to-pack-message.png`, `smart-packer-required-message.png`, `reload-success.png` |

## Alt Text Pattern

Use descriptive alt text that explains the UI state, not just the file name.

Good:

```html
<img src="..." alt="SmartPack Exclusions menu showing configured inputs">
```

Avoid:

```html
<img src="..." alt="screenshot 3">
```
