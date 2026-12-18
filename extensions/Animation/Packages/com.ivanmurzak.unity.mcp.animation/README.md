# Animation extension for OhMyUnityMCP

<div align="center" width="100%">

[![MCP](https://badge.mcpx.dev 'MCP Server')](https://modelcontextprotocol.io/introduction)
[![OpenUPM](https://img.shields.io/npm/v/com.ivanmurzak.unity.mcp.animation?label=OpenUPM&registry_uri=https://package.openupm.com&labelColor=333A41 'OpenUPM package')](https://openupm.com/packages/com.ivanmurzak.unity.mcp.animation/)
[![Unity Editor](https://img.shields.io/badge/Editor-X?style=flat&logo=unity&labelColor=333A41&color=2A2A2A 'Unity Editor supported')](https://unity.com/releases/editor/archive)
[![License](https://img.shields.io/badge/License-Apache--2.0-green?labelColor=333A41)](https://github.com/sanshiyiye/OhMyUnityMCP/blob/main/extensions/Animation/LICENSE)
[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/badges/StandWithUkraine.svg)](https://stand-with-ukraine.pp.ua)

</div>


AI-powered tools for Unity animation workflow. Create and modify AnimationClips and AnimatorControllers directly through natural language commands. Automate repetitive animation tasks like setting up state machines, configuring transitions, and adding keyframes. Ideal for rapid prototyping, procedural animation generation, and streamlining complex animator setups. Built on top of the [OhMyUnityMCP](https://github.com/sanshiyiye/OhMyUnityMCP) platform.

### How to use

- [Instructions](https://github.com/sanshiyiye/OhMyUnityMCP/blob/main/docs/installation.md)
- [Video Tutorial for Visual Studio Code](https://www.youtube.com/watch?v=ZhP7Ju91mOE)
- [Video Tutorial for Visual Studio](https://www.youtube.com/watch?v=RGdak4T69mc)


## AI Animation Tools

AnimationClip tools:

- `animation-create` - Create AnimationClip asset files (.anim)
- `animation-get-data` - Get AnimationClip data (curves, events, frame rate, wrap mode)
- `animation-modify` - Modify AnimationClip (set/remove curves, add events, set properties)

AnimatorController tools:

- `animator-create` - Create AnimatorController asset files (.controller)
- `animator-get-data` - Get AnimatorController data (layers, states, parameters, transitions)
- `animator-modify` - Modify AnimatorController (add/remove states, parameters, transitions)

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
