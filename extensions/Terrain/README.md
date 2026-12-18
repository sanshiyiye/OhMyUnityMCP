# Terrain extension for OhMyUnityMCP

<div align="center" width="100%">

[![MCP](https://badge.mcpx.dev 'MCP Server')](https://modelcontextprotocol.io/introduction)
[![OpenUPM](https://img.shields.io/npm/v/com.ivanmurzak.unity.mcp.terrain?label=OpenUPM&registry_uri=https://package.openupm.com&labelColor=333A41 'OpenUPM package')](https://openupm.com/packages/com.ivanmurzak.unity.mcp.terrain/)
[![Unity Editor](https://img.shields.io/badge/Editor-X?style=flat&logo=unity&labelColor=333A41&color=2A2A2A 'Unity Editor supported')](https://unity.com/releases/editor/archive)
[![License](https://img.shields.io/badge/License-MIT-green?labelColor=333A41)](https://github.com/sanshiyiye/OhMyUnityMCP/blob/main/extensions/Terrain/LICENSE)
[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/badges/StandWithUkraine.svg)](https://stand-with-ukraine.pp.ua)

</div>

<img width="100%" alt="Terrain" src="https://github.com/sanshiyiye/OhMyUnityMCP/raw/main/extensions/Terrain/docs/promo/promo-terrain.gif"/>

AI-powered tools for the Unity [Terrain](https://docs.unity3d.com/Manual/script-Terrain.html) workflow. Create Terrain GameObjects backed by new TerrainData, set heightmap resolution and world size, sculpt and sample heights over a region or the whole terrain, manage TerrainLayers, paint texture layers onto the alphamap, configure detail and tree prototypes, scatter trees, stitch neighbor terrains, and modify any terrain component field directly through natural language commands — no manual inspector navigation. Wraps Unity's built-in **Terrain** modules (`com.unity.modules.terrain` + `com.unity.modules.terrainphysics`). Ideal for rapid greyboxing, procedural landscape generation, and terrain authoring. Built on top of the [OhMyUnityMCP](https://github.com/sanshiyiye/OhMyUnityMCP) platform.

### How to use

- [Instructions](https://github.com/sanshiyiye/OhMyUnityMCP/blob/main/docs/installation.md)
- [Video Tutorial for Visual Studio Code](https://www.youtube.com/watch?v=ZhP7Ju91mOE)
- [Video Tutorial for Visual Studio](https://www.youtube.com/watch?v=RGdak4T69mc)


## RQL (no extension tools)

On the RQL branch of Unity-MCP this package adds no MCP tools: it contributes an RQL module, so agents use
`rql-query` / `rql-mutate` (the `unity-rql` skill carries the full guide with examples). `T` below stands for
`objects | get components | where $ is Terrain`.

| Former tool | RQL |
| --- | --- |
| `terrain-create` | `terrain \| call Create("Island", "Assets/Terrain/Island.asset", 257, "(500, 120, 500)")` (name, dataPath, heightmapResolution, size, position) |
| `terrain-list` / `-get` / `-get-component` | `T \| select $ref gameObject.name terrainData.size terrainData.heightmapResolution terrainData.terrainLayers.name` |
| `terrain-set-heightmap-resolution` / `-set-size` | `T \| set terrainData.heightmapResolution = 513, terrainData.size = "(800, 200, 800)"` (validated, not rounded) |
| `terrain-set-heights` | `T \| call SetHeights(0.6, 100, 100, 32, 32)`, `call SetHeightGrid([[0.1, 0.2], [0.3, 0.4]], 10, 20)` |
| `terrain-sample-heights` | `T \| select s=(terrain.heightStats($))`, `terrain.heights($, x, y, w, h)`, `terrain.heightAt($, worldX, worldZ)` |
| `terrain-add-layer` / `-remove-layer` / `-paint-layer` | `terrain \| call CreateLayer("Assets/Terrain/Grass.terrainlayer", unity.asset("….png"))`, `T \| call AddLayer(…)`, `RemoveLayer(0)`, `PaintLayer(1, 1.0, 0, 0, 64, 64)` |
| `terrain-set-detail-prototypes` / `-set-tree-prototypes` | `T \| call AddDetailPrototype(…)`, `AddTreePrototype(unity.asset("….prefab"))`; `set terrainData.treePrototypes[0] = {prefab: …, bendFactor: 0.3}` |
| `terrain-place-trees` | `T \| call PlaceTrees(0, 200, 0.1, 0.1, 0.5, 0.5)`, `PlaceTreesAt(["(0.5, 0.5)"], 0)`, `ClearTrees()` |
| `terrain-set-neighbors` | `T \| call SetNeighbors(left, top, right, bottom)` |
| `terrain-modify-component` | plain `set` on Terrain / TerrainData members |

## Installation

### Install from Git

Install [OhMyUnityMCP](https://github.com/sanshiyiye/OhMyUnityMCP/blob/main/docs/installation.md) first. In Unity Package Manager, select **Add package from git URL** and enter:

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/extensions/Terrain/Packages/com.ivanmurzak.unity.mcp.terrain#main
```

This extension requires Unity 2022.3 or newer and the core version declared in its manifest.

### Published package via OpenUPM

The package below is published by upstream.

- [Install OpenUPM-CLI](https://github.com/openupm/openupm-cli#installation)
- Open the command line in your Unity project folder

```bash
openupm add com.ivanmurzak.unity.mcp.terrain
```


## Development and releases

This module lives in the OhMyUnityMCP repository and retains its own UPM package and version. See [the shared test and release guide](https://github.com/sanshiyiye/OhMyUnityMCP/blob/main/docs/dev/extensions.md). Installers and signed UPM archives are attached only to this package's component release; unchanged packages are not rebuilt.
