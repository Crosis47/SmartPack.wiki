# Bedrock Setup and Controls

SmartPack 2.2.0 adds controls for players connecting to Paper through Geyser, including linked accounts.

## Server Setup

| Geyser setup | What SmartPack uses on Paper |
| --- | --- |
| Geyser-Spigot on the Paper server | Geyser-Spigot or Floodgate identifies Bedrock sessions. |
| Geyser on a proxy | Install Floodgate on the Paper backend and enable Floodgate data forwarding from the proxy. |

For a proxied Floodgate setup, set `send-floodgate-data: true` on the proxy and use the same Floodgate key on the proxy and backend. Follow the [Floodgate backend API instructions](https://geysermc.org/wiki/floodgate/api/#using-the-api-on-backend-servers).

In Geyser, set `command-suggestions: true` to show the commands available to each Bedrock player. See [[Commands and Permissions|Commands-and-Permissions]] for the settings and permissions that control which subcommands appear.

## Player Controls

| Task | What to do on Bedrock |
| --- | --- |
| Pack materials in command mode | Run `/pack`. If command mode requires a crafting table, meet the server's configured requirement. |
| Pack inventory in item mode | Hold the crafted Smart Packer, use it on a block, and choose **Pack Inventory**. |
| Pack a chest in item mode | Choose **Pack Chest**, then use the held Smart Packer on a chest within 15 seconds. The chest must open for you. |
| Toggle auto mode in item mode | Choose **Enable Auto** or **Disable Auto**. The action appears when auto-pack is available and you have the required permissions. |
| Exclude materials | Run `/pack exclude`. Use the bottom-row **Edit Mode** button to switch between **Next Run Only** and **Permanent**, then click or tap a material. |

The SmartPacker actions normally open as a native Bedrock form. If the server cannot send the form, a chest-style inventory menu offers the same actions. The exclusion menu uses an inventory interface with the extra **Edit Mode** control.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/Crosis47/SmartPack/images/bedrock-smartpacker-actions.jpg">
    <img src="https://raw.githubusercontent.com/wiki/Crosis47/SmartPack/images/bedrock-smartpacker-actions.jpg" alt="The Bedrock SmartPacker form with Pack Inventory, Pack Chest, Disable Auto, and Close" width="820" title="Click to view full size">
  </a>
  <br><strong>Bedrock SmartPacker action menu with auto mode enabled</strong>
</p>

See [[Chest Packing|Chest-Packing]], [[Player Exclusions|Player-Exclusions]], and [Troubleshooting](Troubleshooting#bedrock-controls-or-suggestions-are-missing) for details.
