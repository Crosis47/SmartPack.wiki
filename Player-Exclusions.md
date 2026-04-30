# Player Exclusions

Players can use `/pack exclude` to choose configured input materials that SmartPack should skip.

<p align="center">
  <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-menu-overview.png">
    <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-menu-overview.png" alt="SmartPack Exclusions menu showing configured inputs" width="560" title="Click to view full size">
  </a>
</p>

<details>
  <summary>View larger exclusion menu screenshot</summary>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-menu-overview.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-menu-overview.png" alt="SmartPack Exclusions menu showing configured inputs" width="100%">
    </a>
    <br><strong>Player exclusions overview</strong>
  </p>

</details>

## Menu Controls

| Action | Behavior |
| --- | --- |
| Left-click a material | Toggle a one-time next-run skip |
| Right-click a material | Toggle a persistent skip |
| Green apply button | Save current edits and close |
| Close inventory normally | Save current edits |
| Red cancel button | Revert all edits made during the current menu session |

Glowing slots indicate that an exclusion is currently active for that material.

## One-Time Exclusions

One-time exclusions apply to the next pack cycle only. After that cycle finishes, SmartPack clears the player's next-run exclusions.

This also applies to auto-pack: if the next pack cycle happens automatically, the one-time skip is consumed by that automatic run.

## Persistent Exclusions

Persistent exclusions are saved in:

```text
plugins/SmartPack/player-exclusions.db
```

They remain active across sessions until the player toggles the material again in `/pack exclude`.

## Exclusion States

<table>
  <tr>
    <td width="33%">
      <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-tooltip-normal.png">
        <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-tooltip-normal.png" alt="Tooltip for a normal non-excluded wheat entry" width="100%" title="Click to view full size">
      </a>
      <br><strong>Normal input</strong><br>
      The material is eligible for packing.
    </td>
    <td width="33%">
      <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-tooltip-next-run.png">
        <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-tooltip-next-run.png" alt="Tooltip for a temporary next-run exclusion" width="100%" title="Click to view full size">
      </a>
      <br><strong>Next-run skip</strong><br>
      The material is skipped once.
    </td>
    <td width="33%">
      <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-tooltip-persistent.png">
        <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-tooltip-persistent.png" alt="Tooltip for a persistent copper ingot exclusion" width="100%" title="Click to view full size">
      </a>
      <br><strong>Persistent skip</strong><br>
      The material remains skipped.
    </td>
  </tr>
</table>

<details>
  <summary>View larger exclusion state screenshots</summary>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-tooltip-normal.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-tooltip-normal.png" alt="Tooltip for a normal non-excluded wheat entry" width="100%">
    </a>
    <br><strong>Normal input</strong>
  </p>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-tooltip-next-run.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-tooltip-next-run.png" alt="Tooltip for a temporary next-run exclusion" width="100%">
    </a>
    <br><strong>Next-run skip</strong>
  </p>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-tooltip-persistent.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-tooltip-persistent.png" alt="Tooltip for a persistent copper ingot exclusion" width="100%">
    </a>
    <br><strong>Persistent skip</strong>
  </p>

</details>

## Help And Controls

<table>
  <tr>
    <td width="50%">
      <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-help-tooltip.png">
        <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-help-tooltip.png" alt="Exclusion Help tooltip explaining menu controls" width="100%" title="Click to view full size">
      </a>
      <br><strong>Built-in help</strong><br>
      The info item explains left-click, right-click, glowing slots, apply, and cancel behavior.
    </td>
    <td width="50%">
      <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-controls-apply-cancel.png">
        <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-controls-apply-cancel.png" alt="Cancel Changes tooltip in the exclusion menu" width="100%" title="Click to view full size">
      </a>
      <br><strong>Apply and cancel</strong><br>
      Bottom-row controls let players keep or discard edits from the current menu session.
    </td>
  </tr>
</table>

<details>
  <summary>View larger help and control screenshots</summary>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-help-tooltip.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-help-tooltip.png" alt="Exclusion Help tooltip explaining menu controls" width="100%">
    </a>
    <br><strong>Built-in help</strong>
  </p>

  <p align="center">
    <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-controls-apply-cancel.png">
      <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-controls-apply-cancel.png" alt="Cancel Changes tooltip in the exclusion menu" width="100%">
    </a>
    <br><strong>Apply and cancel controls</strong>
  </p>

</details>

## Skipped Materials Message

After a pack cycle, SmartPack can report configured inputs that were skipped and remain in the player's inventory.

```yml
message:
  info:
    skipped_excluded_materials: "Skipped excluded materials in your inventory: [items]."
```

<p align="center">
  <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-skipped-materials-message.png">
    <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-skipped-materials-message.png" alt="Excluded iron nuggets skipped while gold nuggets pack" width="760" title="Click to view full size">
  </a>
</p>

## Admin Notes

- Exclusions are evaluated against configured input materials.
- Disabled or invalid pack recipes are not useful exclusion targets.
- Persistent exclusions and auto-pack preferences share the same SQLite database file.
- Exclusions are respected by both manual `/pack` and automatic packing.
