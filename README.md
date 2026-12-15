<img src="src/main/resources/assets/instamine/icon.png" width="128">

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

### Download Release

1. Download the latest version from [Modrinth](https://modrinth.com/mod/instamine) or [CurseForge](https://www.curseforge.com/minecraft/mc-mods/instamine).
2. Make sure you have all the required [dependencies](#dependencies).
3. Place all the `.jar` files in your `mods` directory.

### Build From Source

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

```math
\textit{mining speed} = (\underbrace{\mathit{9}}_{\textit{netherite}} + \underbrace{\mathit{26}}_{\textit{Efficiency V}}) \times \underbrace{\mathit{1.4}}_{\textit{Haste II}} = \mathit{49}
```
<br>

```math
\textit{Vanilla} = {\frac{\mathit{49}}{\mathit{3.0 \times 30}} \approx \mathit{0.54}}
\qquad
\textit{Instamine} ={\frac{\mathit{49}}{\mathit{1.5 \times 30}} \approx \mathit{1.09}}
```
<br>

Tool speed, enchantments and effects like Efficiency and Haste still apply as usual. The right tool is still needed for drops, and mining with the wrong tool is still slower. Only mining speed changes. Blast resistance and drops are untouched.

## Configuration

Settings can be changed in-game through the **Mod Menu** config screen, or by editing `config/instamine.json`. Servers don't have the config screen, so the JSON file is the way to go there.

### Settings

Each option appears under the same name in the config screen and in the JSON file.

| Setting | Default | Description |
|---|:---:|---|
| `enabled` | `true` | Master switch. When off, mining is vanilla again, and the other settings are greyed out in the config screen. |
| `hardness` | `1.5` | The hardness every selected block is mined at. `1.5` is the vanilla hardness of stone. |
| `blocks` | [see below](#json-file) | Individual blocks to affect, like `deepslate` or `end stone`. |
| `ores` | `true` | Also affects all 18 stone, deepslate and nether ores. |
| `logs` | `false` | Also affects all 48 log/stem, wood/hyphae and stripped variants. |
| `planks` | `false` | Also affects all 13 overworld and nether planks, bamboo included. |

Block names aren't picky. Capitalization, spaces versus underscores and a `minecraft:` prefix are all ignored. Blocks from other mods work too, by name, and names that don't match any block are skipped.

### Defaults

Every selected block uses the same `hardness` value, `1.5` unless you change it.

| Block | Vanilla hardness | Instamine hardness |
|---|---:|---:|
| Deepslate | 3.0 | 1.5 |
| End stone | 3.0 | 1.5 |
| Cobblestone | 2.0 | 1.5 |
| Cobbled deepslate | 3.5 | 1.5 |
| Ores | 3.0 - 4.5 | 1.5 |

Logs and planks (vanilla 2.0) aren't touched by default until their toggles are on.

### JSON File

`config/instamine.json` is created on first launch with the structure shown below. It's only read at startup, so restart the game after editing it. If the file can't be read, Instamine logs an error and uses the defaults.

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

Any value you leave out falls back to its default, and a `hardness` of 0 or below is ignored.

## License

[MIT license](LICENSE)
