# Player Exclusions

Players can use `/pack exclude` to choose configured input materials that SmartPack should skip.

<p align="center">
  <a href="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-menu-overview.png">
    <img src="https://raw.githubusercontent.com/Crosis47/SmartPack/master/docs/screenshots/exclusions-menu-overview.png" alt="Java Edition SmartPack Exclusions menu showing configured inputs" width="560" title="Click to view full size">
  </a>
  <br><strong>Java Edition menu</strong>
</p>

## Menu Controls

| Edition | Skip once | Skip every run |
| --- | --- | --- |
| Java | Left-click the material | Right-click the material |
| Bedrock | Choose **Edit Mode: Next Run Only**, then click or tap the material | Choose **Edit Mode: Permanent**, then click or tap the material |

On Bedrock, the bottom-row **Edit Mode** button starts in **Next Run Only** each time you open the menu. Use the button to switch modes. Your selection stays active when changing pages.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/Crosis47/SmartPack/images/bedrock-exclusions-permanent.jpg">
    <img src="https://raw.githubusercontent.com/wiki/Crosis47/SmartPack/images/bedrock-exclusions-permanent.jpg" alt="Bedrock SmartPack Exclusions menu with the redstone torch tooltip reading Edit Mode: Permanent" width="820" title="Click to view full size">
  </a>
  <br><strong>Bedrock Edition permanent edit mode</strong>
</p>

On both editions, select the green **Apply Changes** button or close the menu normally to keep edits. The red **Cancel Changes** button restores both types of exclusions to the state when you opened the menu. Chat reports the final item changes when you apply or close the menu. Individual edits are silent, and canceling only reports that changes were canceled.

Glowing slots have an active exclusion.

## One-Time Exclusions

One-time exclusions apply to the next pack cycle only. After that cycle finishes, SmartPack clears the player's next-run exclusions.

This also applies to auto-pack: if the next pack cycle happens automatically, the one-time skip is consumed by that automatic run.

## Persistent Exclusions

Persistent exclusions are saved in:

```text
plugins/SmartPack/player-exclusions.db
```

They remain active across server restarts until the player toggles the material again using the permanent control for their edition.

## Exclusion States

The Java Edition examples below show the three material states.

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
      The Java help item explains left-click and right-click controls. On Bedrock, it explains the current edit mode and how to switch.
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
