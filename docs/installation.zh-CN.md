[English](installation.md) | <b>中文</b> | [日本語](installation.ja.md) | [Español](installation.es.md) | [فارسی](installation.fa.md) | [हिन्दी](installation.hi.md) | [العربية](installation.ar.md)

# 安装指南

我们基于 Unity-MCP (Ivan Murzak) 维护这个分支，让仍在使用 Unity 2021.3 的项目也能接入 MCP。包名沿用 `com.ivanmurzak.unity.mcp`。在 2021.3 中，插件不提供材质变体信息，也不报告 Prefab 实例中移除的子对象。

## 要求

- **OhMyUnityMCP: Unity 2021.3+**
- 项目路径**不能包含空格**。路径中含有空格时，插件会在启动时记录一条错误。
  - ✅ `C:/MyProjects/MyProject`
  - ❌ `C:/My Projects/MyProject`
- 使用 CLI 时：[Node.js](https://nodejs.org/) 22.14 或更高版本。

## 1. 安装插件

### OhMyUnityMCP

安装 Git，确保项目路径不含空格。在 Unity 中打开 **Window → Package Manager → + → Add package from git URL**，粘贴下方地址。

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp#main
```

已有本地仓库？选择 **Add package from disk**，打开 `Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp/package.json`

请通过此 Git 地址或本地源码安装 OhMyUnityMCP。OpenUPM 和发布到 npm 的 CLI 默认仍会安装上游 Unity-MCP。

## 2. 选择 AI 智能体

你只需要一个智能体，它就是你工作时使用的聊天窗口。它必须支持 Skills，或支持在运行期间更新的 MCP 工具。推荐使用 Claude Code。AI Game Developer 窗口和 `unity-mcp-cli setup-mcp` 会为 Claude Code、Claude Desktop、Codex、Cursor、Gemini、GitHub Copilot（CLI、VS Code、Visual Studio）、Antigravity、Cline、Open Code、Rider（Junie）、Unity AI 等写入配置；`unity-mcp-cli setup-mcp --list` 会打印完整列表。其他任何 MCP 客户端都可以使用该窗口中的 JSON 配置。

## 3. 连接智能体

### 自动

1. 在 Unity 中打开项目。
2. 打开 **Window ▸ AI Game Dev**。
3. 点击 **Auto-generate** 生成 Skills（推荐），或为你的智能体点击 **Configure** 配置 MCP。

![AI Game Developer 窗口](img/ai-connector-window.gif)

在终端中也可以完成相同操作：

```bash
unity-mcp-cli setup-skills claude-code ./MyUnityProject
unity-mcp-cli setup-mcp claude-code ./MyUnityProject             # http (default)
unity-mcp-cli setup-mcp cursor ./MyUnityProject --transport stdio
```

### 手动

如果你的智能体不在列表中，请将 AI Game Developer 窗口中显示的 JSON 复制到它的 MCP 配置中。

对于通过自身命令行添加服务器的智能体，请构造用于启动本地服务器的 `<command>`（Custom 模式）。将 `<unityProjectPath>` 替换为项目的完整路径，将 `<port>` 替换为 AI Game Developer 窗口中显示的端口：

| 平台 | `<command>` |
| --- | --- |
| Windows x64 | `"<unityProjectPath>/Library/mcp-server/win-x64/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| Windows x86 | `"<unityProjectPath>/Library/mcp-server/win-x86/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| Windows arm64 | `"<unityProjectPath>/Library/mcp-server/win-arm64/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| macOS Apple Silicon | `"<unityProjectPath>/Library/mcp-server/osx-arm64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| macOS Intel | `"<unityProjectPath>/Library/mcp-server/osx-x64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| Linux x64 | `"<unityProjectPath>/Library/mcp-server/linux-x64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| Linux arm64 | `"<unityProjectPath>/Library/mcp-server/linux-arm64/gamedev-mcp-server" port=<port> client-transport=stdio` |

然后添加它：

```bash
claude mcp add ai-game-developer <command>    # Claude Code
gemini mcp add ai-game-developer <command>    # Gemini CLI
```

GitHub Copilot CLI：运行 `copilot`，然后执行 `/mcp add`，服务器名称填 `ai-game-developer`，类型选 `local`，命令填上面的 `<command>`。

> 在 VS Code 中使用 Copilot 时，请确保已启用 **Agent** 模式。

### 本机 HTTP 连接与验证

使用本机服务器时，在 **Window ▸ AI Game Dev** 中选择 **Custom** 和 **http**，等待面板显示 **Unity: Connected**。将 MCP 客户端指向 `http://127.0.0.1:<port>/mcp`，其中 `<port>` 取自该编辑器的 **Server URL**。本机服务器的 **Authorization Token** 设为 `none` 时，无需凭据即可连接。**Cloud** 连接 `ai-game.dev`，即使 Unity 编辑器运行在本机，也需要登录授权。

同时打开多个 Unity 编辑器时，要核对客户端 URL 的端口是否与目标编辑器一致。客户端里的连接名称只是标签。用 `rql-query` 执行以下只读查询，将返回的场景路径和根对象与目标编辑器核对。

```text
scenes | select name path rootCount
roots | select name
```

## 4. 更新插件

更新前，检查 `Packages/manifest.json` 中 `com.ivanmurzak.unity.mcp` 的依赖声明，以及 `Packages/packages-lock.json` 中该条目的 `source`。

- **从本仓库 `#main` 进行的 Git 安装。** 选择 **Tools ▸ AI Game Developer ▸ Updates ▸ Update OhMyUnityMCP**，或在 Package Manager 中重新添加同一个 Git URL。即使 URL 相同，这两种操作也会向 Unity Package Manager 发起更新请求。
- **固定 Git 修订版或 OpenUPM 安装。** 要切换到本仓库的 `main`，在 Package Manager 中重新添加第 1 步的 Git URL。若要继续固定修订版，使用带目标标签或提交的 Git URL。
- **本地 `file:` 引用。** 保留引用。确认它指向 OhMyUnityMCP 仓库，且工作区干净、当前分支为 `main`，再用 `git pull --ff-only` 快进更新。若有本地改动或分支已分叉，先检查差异。

Git 安装可查看锁文件条目的 `hash`，本地安装可在检出目录运行 `git rev-parse HEAD`。等 Unity 编译完成后，确认 **Update OhMyUnityMCP** 菜单项已出现，并重新执行上面的只读查询。

## 团队设置：更新通知

只有直接从 OpenUPM 安装的插件才会在有新版本时在编辑器启动时显示更新弹窗。*"Do not show again"* 是按用户保存的设置。要为**整个团队**关闭该弹窗，请打开 **Edit ▸ Project Settings ▸ AI Game Developer** 并启用 *"Disable update notifications for the entire team"*。该设置保存在 `ProjectSettings/AI-Game-Developer-UpdateSettings.asset` 中；请提交该文件。同样的开关也位于 **Tools ▸ AI Game Developer ▸ Updates ▸ Disable Update Notifications (Team)**。

## 卸载

1. 打开 **Window ▸ Package Manager**，选择 **AI Game Developer — MCP**，然后点击 **Remove**（或运行 `unity-mcp-cli remove-plugin ./MyUnityProject`）。
2. 关闭 Unity，然后删除 `Assets/Plugins/NuGet` 文件夹及其 `Assets/Plugins/NuGet.meta` 文件。

## 下一步

- [默认 MCP 工具](default-mcp-tools.zh-CN.md)
- [自定义工具与运行时](custom-tools.zh-CN.md)
- [MCP 服务器与连接](mcp-server.zh-CN.md)
