# OhMyUnityMCP

**中文** · [English](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.en.md) · [日本語](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.ja.md) · [Español](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.es.md) · [فارسی](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.fa.md) · [हिन्दी](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.hi.md) · [العربية](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.ar.md)

让 AI 助手直接读取 Unity 场景、排查 Prefab 引用、运行 EditMode 测试。比如，提交场景前，先让它找出哪些对象丢失了脚本，再决定是否修复。

团队可以用 `[AiTool]` 把项目里的 C# 方法变成可调用的工具，例如直接运行现有的资源检查流程。本仓库维护 Unity 插件和 CLI；本地连接使用共享的 [GameDev-MCP-Server](https://github.com/IvanMurzak/GameDev-MCP-Server)。

我们基于 [IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP) 维护这个分支，让仍在使用 Unity 2021.3 的项目也能接入 MCP。包名沿用 `com.ivanmurzak.unity.mcp`。在 2021.3 中，插件不提供材质变体信息，也不报告 Prefab 实例中移除的子对象。

## 快速开始

安装 Git，确保项目路径不含空格。在 Unity 中打开 **Window → Package Manager → + → Add package from git URL**，粘贴下方地址。

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp#codex/unity-2021.3-compatibility
```

已有本地仓库？选择 **Add package from disk**，打开 `Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp/package.json`

打开 **Window → AI Game Dev**。本地连接选 **Custom**；使用云服务选 **Cloud → Authorize**。找到你的客户端，点击 **Configure**。

> 先发一条只读请求验证连接：“列出当前场景的根对象，不要修改任何内容。”

## 使用

**和智能体对话。** 描述你想要的结果,越具体越好。

```text
解释我的场景层级
创建金属质感的金色材质并赋给一个新球体
找到所有没有 Rigidbody 的敌人预制体并添加一个
```

**智能体能做什么**(默认显示的工具):

| 能力 | 工具 | 示例提示词 |
| --- | --- | --- |
| 场景和 GameObject | `rql-query`、`rql-mutate` | *“列出当前打开场景中所有被禁用的 GameObject”* |
| 资源和预制体 | `rql-query`、`rql-mutate` | *“创建一个红色材质并赋给所有立方体”* |
| 控制台和编辑器状态 | `rql-query` | *“控制台里有哪些错误?”* |
| 编辑器中的 C# | `csharp-exec` | *“运行 C#,在地形上的随机位置放置 100 棵树”* |
| 测试 | `tests-run` | *“运行 EditMode 测试并修复失败的部分”* |
| 截图 | `screenshot-isolated` | *“给我看 Player 模型的正面”* |
| 包和 Asset Store | `package-*`、`assetstore-*` | *“安装 Cinemachine”* |
| 工具列表 | `unity-tool-list` | *“你在这里可以使用哪些工具?”* |

你不需要学习 RQL:智能体会自己编写,并向 `rql-schema` 查询所需的每个数据源、类型和调用。在 Unity 编辑器中实测:完成相同任务时,所需的提示 token 比每个操作一个工具的方式少约 5 倍,工具调用也更少,成功率相同([基准测试](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/benchmark.zh-CN.md))。在一个沙盒游戏世界中,使用 RQL 时,智能体每个任务约需 2–3 次工具调用和 7–8k token,成功率 100%;而使用普通反射工具时需要 30–37 次调用和 125–170k token,成功率 67–91%([结果](https://github.com/IvanMurzak/RQL/blob/main/RESULTS.md#33-rql-vs-conventional-reflection-tools))。其他工具已安装,但在你显示之前处于隐藏状态。完整列表:**[默认 MCP 工具](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/default-mcp-tools.zh-CN.md)** 或 [ai-game.dev/docs/tools](https://ai-game.dev/docs/tools)。

**在终端中**(没有编辑器运行时会启动一个无界面编辑器):

```bash
unity-mcp-cli rql 'objects | where name starts-with "Tree" | count'
unity-mcp-cli compile ./MyGame
unity-mcp-cli test ./MyGame --mode PlayMode
```

**自定义工具。** 只需一个带 `[AiToolType]` 的类和一个带 `[AiTool]` 的方法:

```csharp
[AiToolType]
public class Tool_Score
{
    [AiTool("score-reset", Title = "Reset the score")]
    [Description("Sets the player's score to zero.")]
    public string Reset()
    {
        return MainThread.Instance.Run(() =>
        {
            ScoreManager.Instance.Score = 0;
            return "[Success] Score reset.";
        });
    }
}
```

仅编辑器使用的工具请放在 `Editor` 文件夹中；其他位置请用 `#if UNITY_EDITOR || UNITY_MCP_RUNTIME ... #endif` 包裹，因为玩家构建默认不包含 OhMyUnityMCP。提示词、运行时(游戏内)工具和完整示例:**[自定义工具与运行时](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/custom-tools.zh-CN.md)**。

## 客户端设置

AI Game Dev 窗口中的 **Configure** 按钮,或 `unity-mcp-cli setup-mcp <agent> ./MyUnityProject`,会替你写好这些文件(默认使用 Cloud,加 `--transport stdio` 则使用本地)。若要手动配置本地服务器:把插件设为 **Custom**,从窗口中获取 `<port>`,并使用 `<project>/Library/mcp-server/<rid>/` 中对应你平台的二进制文件(`win-x64/gamedev-mcp-server.exe`、`osx-arm64/gamedev-mcp-server`、`linux-x64/gamedev-mcp-server` 等)。

<details>
<summary><b>Claude Code</b> — 项目根目录下的 <code>.mcp.json</code></summary>

```json
{
  "mcpServers": {
    "ai-game-developer": {
      "command": "<project>/Library/mcp-server/win-x64/gamedev-mcp-server.exe",
      "args": ["port=<port>", "client-transport=stdio"]
    }
  }
}
```

</details>

<details>
<summary><b>Cursor</b> — <code>.cursor/mcp.json</code></summary>

```json
{
  "mcpServers": {
    "ai-game-developer": {
      "type": "stdio",
      "command": "<project>/Library/mcp-server/win-x64/gamedev-mcp-server.exe",
      "args": ["port=<port>", "client-transport=stdio"]
    }
  }
}
```

</details>

<details>
<summary><b>Codex</b> — <code>.codex/config.toml</code></summary>

```toml
[mcp_servers.ai-game-developer]
enabled = true
command = "<project>/Library/mcp-server/win-x64/gamedev-mcp-server.exe"
args = ["port=<port>", "client-transport=stdio"]
tool_timeout_sec = 300
```

</details>

其他智能体和手动设置:[安装指南](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/installation.zh-CN.md)。

## 安全与隐私

**最私密的设置:** 连接方式选 **Custom**(本地服务器运行在 `127.0.0.1`,无需账号,项目数据保留在你的电脑上),并在 **Window ▸ AI Game Dev** 中把 **Authorization Token** 设为 `token`,然后再次点击 **Configure**,让智能体发送该密钥。

✅ **插件不开放任何端口** — 它主动向外连接 MCP 服务器。\
✅ **本地服务器仅监听回环地址** — `gamedev-mcp-server` 绑定到 `127.0.0.1`,除非你为托管设置了 `MCP_BIND`。\
✅ **来源检查** — 在所有认证模式下,带有不被允许的 `Origin` 的浏览器请求都会被拒绝(403)。\
✅ **认证模式** — `none`(本地默认)、`token`(智能体和插件都必须发送的同一个共享密钥)、`oauth`(ai-game.dev 账号)。\
✅ **Cloud 中继** — 无状态中继:它在你的智能体和编辑器之间转发工具调用,不检查也不持久保存其内容,也不收集对话、源代码、项目文件、资源或场景数据。它会记录 MCP 事件元数据(事件类型、时间、状态、会话标识符、工具、提示或资源名称、错误详情),这些数据在滚动的 90 天窗口内使用([隐私政策](https://ai-game.dev/legal/privacy))。\
⚠️ **不受保护的情况** — 在 `none` 模式下,你电脑上任何能访问该端口的进程都可以调用工具,而工具以编辑器权限运行(`csharp-exec` 会运行 C#)。在共享电脑上请使用 `token` 模式。

服务器选项和 Docker:[MCP 服务器与连接](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/mcp-server.zh-CN.md)。

## 扩展

扩展是可选的 UPM 包,为特定的 Unity 功能添加工具。

```bash
unity-mcp-cli install-extension com.ivanmurzak.unity.mcp.cinemachine ./MyUnityProject
```

| 扩展 | 新增 | 依赖 |
| --- | --- | --- |
| [Animation](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Animation/README.md) | AnimationClip 和 AnimatorController |  |
| [Cinemachine](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Cinemachine/README.md) | 虚拟相机、目标和相机管线 | `com.unity.cinemachine` 3.1.6+ |
| [InputSystem](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/InputSystem/README.md) | 输入动作资源、映射、动作和绑定 | `com.unity.inputsystem` 1.8.2+ |
| [Navigation](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Navigation/README.md) | NavMesh 表面、烘焙、代理和链接 | `com.unity.ai.navigation` 1.1.7+ |
| [ParticleSystem](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/ParticleSystem/README.md) | ParticleSystem 的发射、形状、曲线和渐变 |  |
| [ProBuilder](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/ProBuilder/README.md) | 可编辑网格:形状、挤出、倒角、材质 | `com.unity.probuilder` 5.2.4+ |
| [Splines](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Splines/README.md) | 样条容器、节点和切线 | `com.unity.splines` 2.8.4+ |
| [Terrain](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Terrain/README.md) | 地形:高度图、雕刻和采样 |  |
| [Tilemap](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Tilemap/README.md) | Grid 和 Tilemap:绘制、填充和读取瓦片 | `com.unity.2d.tilemap.extras` 3.1.3+ |
| [Timeline](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Timeline/README.md) | Timeline 资源、轨道、片段和标记 | `com.unity.timeline` 1.8.12+ |

所需的 Unity 包会随扩展一起安装。也可以在 AI Game Dev 窗口的 **Extensions** 部分安装扩展。

## 文档

| 页面 | 内容 |
| --- | --- |
| [安装指南](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/installation.zh-CN.md) | 安装方式、连接智能体、手动 MCP 配置、团队设置、卸载 |
| [基准测试](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/benchmark.zh-CN.md) | Unity 编辑器和沙盒中的测量:使用 RQL 工具时的 token、工具调用和成功率 |
| [默认 MCP 工具](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/default-mcp-tools.zh-CN.md) | 所有内置工具、RQL 数据源、1.0.0 中移除的工具及其 RQL 等价写法 |
| [自定义工具与运行时](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/custom-tools.zh-CN.md) | 编写工具和提示词;在游戏中使用 MCP |
| [MCP 服务器与连接](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/mcp-server.zh-CN.md) | Cloud 和 Custom 模式、插件环境变量、本地服务器 |
| [Docker 部署](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/DOCKER_DEPLOYMENT.zh-CN.md) | 在容器中运行 MCP 服务器 |
| [在 CI 中禁用](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/ci-disable.zh-CN.md) | 让插件不参与普通的 CI 测试运行 |
| [CLI 参考](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/cli/docs/README.zh-CN.md) | `unity-mcp-cli` 的所有命令和选项 |
| [开发指南](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/dev/Development.zh-CN.md) | 面向贡献者:仓库结构、代码风格、测试和 CI |

## 许可证

**可免费用于游戏开发,包括商业游戏。** 插件采用 [Apache-2.0](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/LICENSE) 许可证。它使用了 [RQL](https://github.com/IvanMurzak/RQL) 和 [Code-Exec](https://github.com/IvanMurzak/Code-Exec),二者采用 PolyForm Shield 1.0.0 许可证:该许可证仅限制开发与之竞争的游戏开发 AI 工具的公司。游戏开发者可以自由使用全部内容。
