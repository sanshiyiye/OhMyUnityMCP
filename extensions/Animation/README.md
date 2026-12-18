# Animation extension for OhMyUnityMCP

<div align="center" width="100%">

[![MCP](https://badge.mcpx.dev 'MCP Server')](https://modelcontextprotocol.io/introduction)
[![OpenUPM](https://img.shields.io/npm/v/com.ivanmurzak.unity.mcp.animation?label=OpenUPM&registry_uri=https://package.openupm.com&labelColor=333A41 'OpenUPM package')](https://openupm.com/packages/com.ivanmurzak.unity.mcp.animation/)
[![Unity Editor](https://img.shields.io/badge/Editor-X?style=flat&logo=unity&labelColor=333A41&color=2A2A2A 'Unity Editor supported')](https://unity.com/releases/editor/archive)
[![License](https://img.shields.io/badge/License-Apache--2.0-green?labelColor=333A41)](https://github.com/sanshiyiye/OhMyUnityMCP/blob/main/extensions/Animation/LICENSE)
[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/badges/StandWithUkraine.svg)](https://stand-with-ukraine.pp.ua)

</div>

<img width="100%" alt="Stats" src="https://github.com/sanshiyiye/OhMyUnityMCP/raw/main/extensions/Animation/docs/img/ai-animation-glitch.gif"/>

AI-powered tools for Unity animation workflow. Create and modify AnimationClips and AnimatorControllers directly through natural language commands. Automate repetitive animation tasks like setting up state machines, configuring transitions, and adding keyframes. Ideal for rapid prototyping, procedural animation generation, and streamlining complex animator setups. Built on top of the [OhMyUnityMCP](https://github.com/sanshiyiye/OhMyUnityMCP) platform.

### How to use

- [Instructions](https://github.com/sanshiyiye/OhMyUnityMCP/blob/main/docs/installation.md)
- [Video Tutorial for Visual Studio Code](https://www.youtube.com/watch?v=ZhP7Ju91mOE)
- [Video Tutorial for Visual Studio](https://www.youtube.com/watch?v=RGdak4T69mc)


## RQL (no extension tools)

With Unity-MCP 1.0.0 this package adds no MCP tools: it contributes an RQL module, so agents use
`rql-query` / `rql-mutate` (the `unity-rql` skill carries the full guide with examples).

| Former tool | RQL |
| --- | --- |
| `animation-create` | `animation \| call CreateClip("Assets/Animations/Walk.anim", 30, true)` (path, frameRate, loop) |
| `animation-get-data` | `unity.asset("….anim") \| select name length frameRate isLooping`, `… \| get curves \| select path type property keys`, `… \| get events` |
| `animation-modify` | `call SetCurve("", "Transform", "localPosition.y", [[0, 0], [1, 2]])`, `RemoveCurve`, `ClearCurves`, `AddEvent(0.5, "Footstep")`, `RemoveEvent`, `ClearEvents`; `set frameRate = 30, wrapMode = "Loop", settings.loopTime = true`, `set curves[0].keys[1].value = 2`, `set events[0].time = 0.25` |
| `animator-create` | `animation \| call CreateController("Assets/Animations/Player.controller")` |
| `animator-get-data` | `unity.asset("….controller") \| get layers \| get states \| select name speed motion.name transitions.destinationState.name`, `… \| get parameters` |
| `animator-modify` | `call AddParameter("Speed", "Float")`, `RemoveParameter`, `AddLayer`, `RemoveLayer`, `AddState("Walk", unity.asset("….anim"))`, `RemoveState`, `SetDefaultState`, `AddTransition("Idle", "Walk", "Speed", "Greater", 0.1)`, `AddAnyStateTransition`, `RemoveTransition`; `… \| get states \| where name == "Walk" \| set speed = 1.5` |

## Installation

### Install from Git

Install [OhMyUnityMCP](https://github.com/sanshiyiye/OhMyUnityMCP/blob/main/docs/installation.md) first. In Unity Package Manager, select **Add package from git URL** and enter:

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/extensions/Animation/Packages/com.ivanmurzak.unity.mcp.animation#main
```

This extension requires Unity 2022.3 or newer and the core version declared in its manifest.

### Published package via OpenUPM

The package below is published by upstream.

- [⬇️ Install OpenUPM-CLI](https://github.com/openupm/openupm-cli#installation)
- 📟 Open the command line in your Unity project folder

```bash
openupm add com.ivanmurzak.unity.mcp.animation
```


## Development and releases

This module lives in the OhMyUnityMCP repository and retains its own UPM package and version. See [the shared test and release guide](https://github.com/sanshiyiye/OhMyUnityMCP/blob/main/docs/dev/extensions.md). Installers and signed UPM archives are attached only to this package's component release; unchanged packages are not rebuilt.
