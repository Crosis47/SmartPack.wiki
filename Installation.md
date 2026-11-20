# Installation

SmartPack is a server plugin for Paper. Players use their normal Minecraft client. See [[Bedrock Setup and Controls|Bedrock-Setup-and-Controls]] if your server accepts Bedrock connections through Geyser.

## Requirements

| Paper versions verified with the same SmartPack JAR | Server Java |
| --- | --- |
| `1.21.11` | `21+` |
| `26.1.2` and `26.3` | `25+` |

Paper `1.21.11` is the minimum supported version. The default build uses the Paper `26.3` API and emits Java 21 bytecode. See the [SmartPack 2.2.0 compatibility run](https://github.com/Crosis47/SmartPack/actions/runs/44757259156) for the compile and server checks.

## Install On A Server

1. Download `smartpack-<version>.jar` from [GitHub Releases](https://github.com/Crosis47/SmartPack/releases/latest).
2. Stop the server and put the JAR in `plugins/`. When upgrading, replace the old SmartPack JAR.
3. Start the server. SmartPack creates its configuration in `plugins/SmartPack/`.
4. Try `/pack` near a crafting table with at least nine iron ingots, then try `/pack exclude`.
5. After editing `plugins/SmartPack/config.yml`, run `/pack reload`.

## Build From Source

Install JDK 25 or newer and Maven 3.x, then run `mvn clean package` from the SmartPack source checkout. The final JAR is `target/smartpack-<version>.jar`. Maven uses the repository's `.mvn/repository` cache.

## Files Created By The Plugin

| File | Purpose |
| --- | --- |
| `plugins/SmartPack/config.yml` | Main server configuration |
| `plugins/SmartPack/player-exclusions.db` | Persistent per-player exclusions and auto-pack preferences |

## First Configuration Checks

After the first startup, check these settings before opening the plugin to players:

| Setting | Why It Matters |
| --- | --- |
| `activation.mode` | Chooses `/pack` command mode or crafted Smart Packer item mode |
| `requirements.crafting_table_mode` | Controls when crafting tables are required |
| `chest_pack.enabled` | Enables or disables chest inventory packing |
| `auto_pack.enabled` | Enables or disables server-wide automatic packing |
| `pack.*` | Controls the actual material conversions |
| `validation.disable_non_reversible_recipes` | Can block custom recipes that do not appear reversible |

## Suggested Permission Setup

For a normal survival server:

| Group | Permissions |
| --- | --- |
| Players | `smartpack.use`, `smartpack.chest` if chest packing is allowed |
| Trusted or donor groups | `smartpack.auto` |
| Staff | `smartpack.use` and `smartpack.reload`, optionally `smartpack.cooldown.bypass` for testing |

`smartpack.use` and `smartpack.chest` default to `true`, `smartpack.auto` and `smartpack.cooldown.bypass` default to `false`, and `smartpack.reload` defaults to `op`.

## Updating

SmartPack merges new default config keys into existing configs and updates the internal `config-version` marker. Existing custom recipe entries are not intentionally replaced by the default file merge.

Back up `plugins/SmartPack/` before replacing the JAR so you can restore your config and player preferences. Start the server with the new JAR and check the console for config warnings. If you make config edits after startup, run `/pack reload` and test packing in your configured activation mode.
