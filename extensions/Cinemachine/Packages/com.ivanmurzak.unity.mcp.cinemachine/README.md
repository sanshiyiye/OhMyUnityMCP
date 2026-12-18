# Cinemachine extension for OhMyUnityMCP

<div align="center" width="100%">

[![MCP](https://badge.mcpx.dev 'MCP Server')](https://modelcontextprotocol.io/introduction)
[![OpenUPM](https://img.shields.io/npm/v/com.ivanmurzak.unity.mcp.cinemachine?label=OpenUPM&registry_uri=https://package.openupm.com&labelColor=333A41 'OpenUPM package')](https://openupm.com/packages/com.ivanmurzak.unity.mcp.cinemachine/)
[![Unity Editor](https://img.shields.io/badge/Editor-X?style=flat&logo=unity&labelColor=333A41&color=2A2A2A 'Unity Editor supported')](https://unity.com/releases/editor/archive)
[License](https://github.com/sanshiyiye/OhMyUnityMCP/blob/main/extensions/Cinemachine/LICENSE)
[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/badges/StandWithUkraine.svg)](https://stand-with-ukraine.pp.ua)

</div>

AI-powered tools for the Unity [Cinemachine](https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1) workflow. Create and configure virtual cameras, set Follow / Look At targets, build the camera pipeline (Body / Aim / Noise / Lens), tune priorities and default blends, and modify any Cinemachine component field directly through natural language commands — no manual inspector navigation. Wraps `com.unity.cinemachine` **3.1.6**. Ideal for rapid camera blocking, cutscene setup, and procedural camera rigs. Built on top of the [OhMyUnityMCP](https://github.com/sanshiyiye/OhMyUnityMCP) platform.

### How to use

- [Instructions](https://github.com/sanshiyiye/OhMyUnityMCP/blob/main/docs/installation.md)
- [Video Tutorial for Visual Studio Code](https://www.youtube.com/watch?v=ZhP7Ju91mOE)
- [Video Tutorial for Visual Studio](https://www.youtube.com/watch?v=RGdak4T69mc)


## AI Cinemachine Tools

Tools, grouped by purpose:

### Camera lifecycle

- `cinemachine-camera-create` - Create a `CinemachineCamera` GameObject in the active scene
- `cinemachine-camera-list` - List all Cinemachine cameras in the scene
- `cinemachine-camera-get` - Get a Cinemachine camera's data (priority, lens, pipeline, targets)
- `cinemachine-brain-ensure` - Ensure a `CinemachineBrain` exists on the main/target Unity `Camera`

### Targets & framing

- `cinemachine-set-targets` - Set the Follow and/or Look At targets on a camera
- `cinemachine-set-priority` - Set a camera's priority (which camera the Brain activates)
- `cinemachine-set-lens` - Set lens settings (FOV / focal length, near/far clip, dutch)

### Pipeline components

- `cinemachine-set-body` - Set the Body (position-control) component (e.g. `CinemachineFollow`)
- `cinemachine-set-aim` - Set the Aim (rotation-control) component (e.g. `CinemachineRotationComposer`)
- `cinemachine-set-noise` - Set the Noise (`CinemachineBasicMultiChannelPerlin`) component
- `cinemachine-add-extension` - Add a Cinemachine extension (e.g. Deoccluder, Confiner)

### Blends & generic

- `cinemachine-set-default-blend` - Set the Brain's default blend (style + time)
- `cinemachine-get` - Generic read: serialize any Cinemachine component on a GameObject

## Installation

### Install from Git

Install [OhMyUnityMCP](https://github.com/sanshiyiye/OhMyUnityMCP/blob/main/docs/installation.md) first. In Unity Package Manager, select **Add package from git URL** and enter:

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/extensions/Cinemachine/Packages/com.ivanmurzak.unity.mcp.cinemachine#main
```

This extension requires Unity 2022.3 or newer and the core version declared in its manifest.

### Published package via OpenUPM

The package below is published by upstream.

- [Install OpenUPM-CLI](https://github.com/openupm/openupm-cli#installation)
- Open the command line in your Unity project folder

```bash
openupm add com.ivanmurzak.unity.mcp.cinemachine
```
