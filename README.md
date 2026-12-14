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
Versions below are for the latest release of the game:

| Dependency | Version | Required |
|---|---|:---:|
| [Fabric Loader](https://fabricmc.net/use/installer/) | 0.20.1 + | Yes |
| [Cloth Config API](https://modrinth.com/mod/cloth-config/versions) | 26.4.162 + | Yes |
| [Mod Menu](https://modrinth.com/mod/modmenu/versions) | 22.0.0-rc.1 + | No |


## Installation

### Method #1: Download Release

1. Download the latest version from [Modrinth](https://modrinth.com/mod/instamine) or [CurseForge](https://www.curseforge.com/minecraft/mc-mods/instamine).
2. Make sure you have all the required [dependencies](#dependencies).
3. Place all the `.jar` files in your `mods` directory.

### Method #2: Build From Source

The gradle wrapper is already included, however you still need Java 25.

```bash
# Windows
./gradlew.bat build

# macOS / Linux
./gradlew build
```

The built `.jar` should be located under `build/libs` with the corresponding version tag.

## How It Works

Instamine doesn't edit the blocks themselves. It hooks into the game's mining progress calculation, which decides how much of a block you break in a single tick:

<br>

```math
\textit{progress per tick} = \frac{\textit{mining speed}}{\textit{hardness} \times \mathit{k}}
\qquad
\mathit{k} = \begin{cases}
\mathit{30} & \textit{if your tool can harvest the block} \cr
\mathit{100} & \textit{otherwise}
\end{cases}
```

<br>

A block is instamined when this value reaches 1 or more in a single tick. For selected blocks, Instamine keeps the vanilla formula but divides by the configured hardness instead of the block's own.

For example, take deepslate, mined while standing on land with a netherite pickaxe, Efficiency V and Haste II:

<br>

```math
\textit{mining speed} = (\underbrace{\mathit{9}}_{\textit{netherite}} + \underbrace{\mathit{26}}_{\textit{Efficiency V}}) \times \underbrace{\mathit{1.4}}_{\textit{Haste II}} = \mathit{49}
```

<br>

```math
\underbrace{\frac{\mathit{49}}{\mathit{3.0 \times 30}} \approx \mathit{0.54}}_{\textit{vanilla}}
\qquad
\underbrace{\frac{\mathit{49}}{\mathit{1.5 \times 30}} \approx \mathit{1.09}}_{\textit{Instamine}}
```

<br>

Tool speed, enchantments and effects like Efficiency and Haste still apply as usual. The right tool is still needed for drops, and mining with the wrong tool is still slower. Only mining speed changes. Blast resistance and drops are untouched.

## Configuration

### Defaults

Every selected block uses the same target value. The default, `1.5`, is the vanilla hardness of stone.

| Block | Vanilla hardness | Instamine hardness |
|---|---:|---:|
| Deepslate | 3.0 | 1.5 |
| End stone | 3.0 | 1.5 |
| Cobblestone | 2.0 | 1.5 |
| Cobbled deepslate | 3.5 | 1.5 |
| Ores | 3.0 - 4.5 | 1.5 |
| Logs, wood & planks | 2.0 | 2.0 (configurable) |

### Toggles

Rather than typing blocks separately into the block list, ores, logs and planks each get their own dedicated toggle.

| Toggle | Spans | Default |
|---|---|---:|
| Ores | All 18 stone, deepslate and nether variants | On |
| Logs | All 48 log/stem, wood/hyphae, and stripped variants | Off |
| Planks | All 13 overworld including bamboo planks and nether variants | Off |

### JSON File

`config/instamine.json` is created on first launch using the structure shown under. It can be modified on servers that does not have access to the config screen.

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

## Additionally

### Mining Requirements

Instamine does not guarantee instant mining. Mining speed, tool effectiveness, enchantments and status effects still affect mining progress as usual.

### Mod Compatibility

Instamine modifies vanilla mining progress calculations without altering block properties. Modded blocks are supported and can be added to the block list using their registered block identifiers.

### Multiplayer & Servers

Instamine is server-side. Only the server needs it installed. Client installation is still recommended for consistent mining animations.

### Client & Singleplayer

Instamine works flawlessly on Integrated servers (Singleplayer & LAN). Installing it client-side alone has however no effect on external servers.

### Server Configuration

External servers might not be able to see the Mod Menu (I'm not sure). Regardless, you can still edit `config/instamine.json` directly, after its generation.

### Server Dependency

Even though it is not directly used, Cloth Config API is still a requirement for external servers.

## License

[MIT license](LICENSE)