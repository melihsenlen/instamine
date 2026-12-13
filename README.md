<img src="src/main/resources/assets/instamine/icon.png" alt="Instamine icon" width="128">

# Instamine

Mining deepslate has always felt inconsistent. Same tools, same enchants, slower mining speed for no meaningful gameplay reason.

Instamine fixes that by reducing the hardness of **selected blocks** to match the hardness of regular stone. This means with **Efficiency V & Haste II**, affected blocks become practically **instamineable**, just like stone.

## Features

- Makes **deepslate** and **end stone** instamineable out of the box
- Fully customizable block list through the **Mod Menu** config screen
- Configurable target hardness for those who have other things in mind
- Dedicated toggles for ores, logs and planks, plus a master on/off switch

## Dependencies
Versions below are for the latest release:

| Dependency | Version | Required |
|---|---|:---:|
| Minecraft | 26.4 | Yes |
| [Fabric Loader](https://fabricmc.net/use/installer/) | 0.20.1 + | Yes |
| [Cloth Config API](https://modrinth.com/mod/cloth-config/versions) | 26.4.162 + | Yes |
| [Mod Menu](https://modrinth.com/mod/modmenu/versions) | 22.0.0-rc.1 + | No |

## Installation

### Method #1: Download Release

1. Download the latest version from [Modrinth](https://modrinth.com/mod/instamine) or [CurseForge](https://www.curseforge.com/minecraft/mc-mods/instamine).
2. Make sure you have all the required [dependencies](#dependencies).
3. Place all the `.jar` files in your `mods` directory.

### Method #2: Build From Source

Requirements:

- Java 25
- Gradle 9.8.2

The wrapper is already included, so you just have to build it.

```bash
# Windows
.\gradlew.bat build

# macOS / Linux
./gradlew build
```

The built `.jar` should be located under `build/libs` with the corresponding version tag.

## How It Works

Instamine doesn't edit the blocks themselves. It hooks into the game's mining progress calculation, which decides how much of a block you break in a single tick:

<br>

```math
\textsf{progress per tick} = \frac{\textsf{mining speed}}{\textsf{hardness} \times \mathsf{k}},
\qquad
\mathsf{k} = \begin{cases}
\mathsf{30} & \textsf{if your tool can harvest the block} \cr
\mathsf{100} & \textsf{otherwise}
\end{cases}
```

<br>

A block is instamined when this value reaches 1 or more in a single tick. For selected blocks, Instamine keeps the vanilla formula but divides by the configured hardness instead of the block's own.

For example, take deepslate, mined while standing on land with a netherite pickaxe, Efficiency V and Haste II:

<br>

```math
\textsf{mining speed} = (\underbrace{\mathsf{9}}_{\textsf{netherite}} + \underbrace{\mathsf{26}}_{\textsf{Efficiency V}}) \times \underbrace{\mathsf{1.4}}_{\textsf{Haste II}} = \mathsf{49}
```

<br>

```math
\underbrace{\frac{\mathsf{49}}{\mathsf{3.0 \times 30}} \approx \mathsf{0.54}}_{\textsf{vanilla}}
\qquad
\underbrace{\frac{\mathsf{49}}{\mathsf{1.5 \times 30}} \approx \mathsf{1.09}}_{\textsf{Instamine}}
```

<br>

Tool speed, enchantments and effects like Efficiency and Haste still apply as usual. The right tool is still needed for drops, and mining with the wrong tool is still slower. Only mining speed changes. Blast resistance and drops are untouched.

## Configuration

The mod configuration includes the block list, the ore and log toggles, the hardness value and the master switch. All of it can be edited through Mod Menu, or directly in `config/instamine.json` after its generation.

### Defaults

| Block | Vanilla hardness | Instamine hardness |
|---|---:|---:|
| Deepslate | 3.0 | 1.5 |
| End stone | 3.0 | 1.5 |
| Cobblestone | 2.0 | 1.5 |
| Cobbled deepslate | 3.5 | 1.5 |
| Ores | 3.0 - 4.5 | 1.5 |
| Logs, wood & planks | 2.0 | 2.0 (by default) |

`1.5` is the vanilla hardness of stone, and yes, cobblestone is not instamineable in vanilla. It's also the default target, and every selected block uses the same value.

### Toggles

Rather than typing blocks separately into the block list, ores and logs each get their own dedicated toggle in the config screen.

| Toggle | Spans | Default |
|---|---|---:|
| Ores | All 18 stone, deepslate and nether variants | On |
| Logs | All 48 log/stem, wood/hyphae, and stripped variants | Off |
| Planks | All 13 overworld including bamboo planks and nether variants | Off |

Everything else, individual blocks like `deepslate` or `end stone`, still goes in the block list.

### Config file

`config/instamine.json` is created on first launch with these defaults:

```json
{
  "blocks": [
    "deepslate",
    "end stone",
    "cobblestone",
    "cobbled deepslate"
  ],
  "hardness": 1.5,
  "enabled": true,
  "ores": true,
  "logs": false,
  "planks": false
}
```

Dedicated servers don't have Mod Menu, so edit the file there.

## Multiplayer

- Dedicated servers still need Cloth Config installed.
- Having the mod client-side only won't let you instamine on servers that don't have the mod installed.

Instamine works server-side for all players, technically even without the mod installed on their client. Installing it on the client too is recommended however, mainly so that the mining animation stays visually consistent. 

## License

[MIT license](LICENSE)