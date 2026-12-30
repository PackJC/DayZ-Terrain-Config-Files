# DayZ Terrain Config Files

The default files you need when you start a custom DayZ map, plus links to the tools that go with them. They are filled in for a map named `smokymountains`.

## Files

| File | What it is |
| --- | --- |
| [`config.cpp`](config.cpp) | The map's config: `CfgPatches`, `CfgWorlds` and `CfgWorldList`, built on `ChernarusPlus`, with the grid, start time, weather, navmesh and outside-terrain settings. |
| [`layers.cfg`](layers.cfg) | Fifteen vanilla ground surfaces (grass, dirt, rock, gravel, broadleaf, conifer and concrete) and the mask color that paints each one. |
| [`MapLegend.png`](MapLegend.png) | The legend picture that `layers.cfg` points to. |
| [`buldozer.c`](buldozer.c) | A Buldozer script that sets the view distance, brightness, weather and date. The useful calls are explained in its comments. |

## Setup

1. Copy the files into your map's project folder.
2. Replace every `smokymountains` in `config.cpp` with your map's name. `worldName` is the path of your `.wrp` file.
3. In `layers.cfg`, set the legend's `picture` to where you keep `MapLegend.png`, and match the colors to the ones in your surface mask.
4. Set `centerPosition`, the `Grid` offsets and the `ils` runway positions in `config.cpp` to suit your terrain's size.
5. Name `buldozer.c` and its `BuldozerMain` function after your Buldozer user name. They already match if you start Buldozer with `-name=Buldozer`. Press F10 in Buldozer to run it.

## Tools

| Tool | What it's for |
| --- | --- |
| [QGIS](https://qgis.org/download/) | Working with real-world elevation and map data. |
| [QGIS Game Terrains](https://gitlab.com/Adanteh/qgis-game-terrains/-/wikis/home) | The QGIS add-on for exporting game terrains. |
| DayZ Tools | Terrain Builder, Buldozer and the rest of the official tools. Free in your Steam library, under Tools. |
| [Mikero's tools](https://mikero.bytex.digital/Downloads) | DeOgg, dayz2p, DePbo, MakePbo and PboProject. |
| [DayZ Community Offline Mode](https://github.com/Arkensor/DayZCommunityOfflineMode) | Testing your map without a server. |

## Help

Ask in the [Discord](https://discord.gg/G8uSGZ8yyf), or open an issue on [GitHub](https://github.com/PackJC/DayZ-Terrain-Config-Files/issues).
