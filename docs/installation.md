<b>English</b> | [中文](installation.zh-CN.md) | [日本語](installation.ja.md) | [Español](installation.es.md) | [فارسی](installation.fa.md) | [हिन्दी](installation.hi.md) | [العربية](installation.ar.md)

# Installation guide

We maintain this fork of Unity-MCP (Ivan Murzak) for projects that still use Unity 2021.3. The package ID stays `com.ivanmurzak.unity.mcp`. Material Variants and removed prefab children are not available through the plugin on 2021.3.

## Requirements

- **OhMyUnityMCP: Unity 2021.3+**
- A project path **without spaces**. The plugin logs an error at startup when the path contains one.
  - ✅ `C:/MyProjects/MyProject`
  - ❌ `C:/My Projects/MyProject`
- For the CLI: [Node.js](https://nodejs.org/) 22.14 or newer.

## 1. Install the plugin

### OhMyUnityMCP

In **Window → Package Manager → + → Add package from git URL**, paste the following URL. Git must be installed and the project path must not contain spaces.

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp#main
```

Local checkout: choose **Add package from disk** and select `Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp/package.json`

Use this Git URL or the local sources to install OhMyUnityMCP. OpenUPM and the npm CLI install upstream Unity-MCP by default.

## 2. Pick an AI agent

You need one agent; it is the chat window you work in. It must support Skills or MCP tools that update while it runs. Claude Code is recommended. The AI Game Developer window and `unity-mcp-cli setup-mcp` write the config for you for Claude Code, Claude Desktop, Codex, Cursor, Gemini, GitHub Copilot (CLI, VS Code, Visual Studio), Antigravity, Cline, Open Code, Rider (Junie), Unity AI and others; `unity-mcp-cli setup-mcp --list` prints the full list. Any other MCP client works with the JSON config from the window.

## 3. Connect the agent

### Automatic

1. Open the project in Unity.
2. Open **Window ▸ AI Game Dev**.
3. Click **Auto-generate** Skills (recommended), or **Configure** MCP for your agent.

![AI Game Developer window](img/ai-connector-window.gif)

The same from the terminal:

```bash
unity-mcp-cli setup-skills claude-code ./MyUnityProject
unity-mcp-cli setup-mcp claude-code ./MyUnityProject             # http (default)
unity-mcp-cli setup-mcp cursor ./MyUnityProject --transport stdio
```

### Manual

If your agent is not in the list, copy the JSON shown in the AI Game Developer window into its MCP configuration.

For an agent that adds servers from its own command line, build the `<command>` that starts the local server (Custom mode). Replace `<unityProjectPath>` with the full project path and `<port>` with the port from the AI Game Developer window:

| Platform | `<command>` |
| --- | --- |
| Windows x64 | `"<unityProjectPath>/Library/mcp-server/win-x64/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| Windows x86 | `"<unityProjectPath>/Library/mcp-server/win-x86/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| Windows arm64 | `"<unityProjectPath>/Library/mcp-server/win-arm64/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| macOS Apple Silicon | `"<unityProjectPath>/Library/mcp-server/osx-arm64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| macOS Intel | `"<unityProjectPath>/Library/mcp-server/osx-x64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| Linux x64 | `"<unityProjectPath>/Library/mcp-server/linux-x64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| Linux arm64 | `"<unityProjectPath>/Library/mcp-server/linux-arm64/gamedev-mcp-server" port=<port> client-transport=stdio` |

Then add it:

```bash
claude mcp add ai-game-developer <command>    # Claude Code
gemini mcp add ai-game-developer <command>    # Gemini CLI
```

GitHub Copilot CLI: run `copilot`, then `/mcp add` with server name `ai-game-developer`, type `local` and the `<command>` above.

> In VS Code with Copilot, make sure **Agent** mode is enabled.

### Local HTTP and connection check

For a local server, open **Window ▸ AI Game Dev**, select **Custom** and **http**, and wait for **Unity: Connected**. Use `http://127.0.0.1:<port>/mcp` in the MCP client, taking `<port>` from **Server URL** in that Editor. A local server with **Authorization Token** set to `none` accepts connections without credentials. **Cloud** connects to `ai-game.dev` and requires sign-in even when the Editor runs locally.

When several Unity Editors are open, match the client URL to the target Editor’s port. The connection name in the client is only a label. Run these read-only queries with `rql-query` and compare the scene path and root objects with the target Editor.

```text
scenes | select name path rootCount
roots | select name
```

## 4. Update the plugin

Check `com.ivanmurzak.unity.mcp` in `Packages/manifest.json` and its `source` in `Packages/packages-lock.json` before updating.

- **Git from this repository’s `#main`.** Select **Tools ▸ AI Game Developer ▸ Updates ▸ Update OhMyUnityMCP** or add the same Git URL again in Package Manager. Both submit an update request to Unity Package Manager, even if the URL has not changed.
- **Pinned Git revision or OpenUPM.** To move to this repository’s `main`, re-add the Git URL from step 1 in Package Manager. To keep a pinned revision, use the URL with the intended tag or commit.
- **Local `file:` reference.** Keep the reference. Check that it points to an OhMyUnityMCP checkout on a clean `main`, then fast-forward it with `git pull --ff-only`. If there are local changes or the branches have diverged, inspect the difference before updating.

For a Git installation, check the resolved commit in the lock entry’s `hash`. For a local installation, check `git rev-parse HEAD` in the checkout. Wait for Unity to finish compiling, confirm the **Update OhMyUnityMCP** menu item is present, and repeat the read-only connection check above.

## Team settings: update notifications

For direct OpenUPM installations, the plugin shows an update popup at Editor startup when OpenUPM has a newer version. *"Do not show again"* is a per-user setting. To turn the popup off for the **whole team**, open **Edit ▸ Project Settings ▸ AI Game Developer** and enable *"Disable update notifications for the entire team"*. The setting is saved to `ProjectSettings/AI-Game-Developer-UpdateSettings.asset`; commit that file. The same toggle is in **Tools ▸ AI Game Developer ▸ Updates ▸ Disable Update Notifications (Team)**.

## Uninstall

1. Open **Window ▸ Package Manager**, select **AI Game Developer — MCP**, and click **Remove** (or run `unity-mcp-cli remove-plugin ./MyUnityProject`).
2. Close Unity, then delete the `Assets/Plugins/NuGet` folder and its `Assets/Plugins/NuGet.meta` file.

## Next

- [Default MCP tools](default-mcp-tools.md)
- [Custom tools and runtime](custom-tools.md)
- [MCP server and connection](mcp-server.md)
