# OhMyUnityMCP

[中文](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/README.md) · **English** · [日本語](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.ja.md) · [Español](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.es.md) · [فارسی](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.fa.md) · [हिन्दी](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.hi.md) · [العربية](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.ar.md)

Connect your AI assistant to the Unity Editor. Ask it to inspect a scene, find broken prefab references or run EditMode tests before you change anything.

For project-specific workflows, expose your own C# methods with `[AiTool]`. This repository contains the Unity plugin and CLI. Local connections use the shared [GameDev-MCP-Server](https://github.com/IvanMurzak/GameDev-MCP-Server).

We maintain this fork of [IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP) for projects that still use Unity 2021.3. The package ID stays `com.ivanmurzak.unity.mcp`. Material Variants and removed prefab children are not available through the plugin on 2021.3.

## Quick start

In **Window → Package Manager → + → Add package from git URL**, paste the following URL. Git must be installed and the project path must not contain spaces.

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp#codex/unity-2021.3-compatibility
```

Local checkout: choose **Add package from disk** and select `Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp/package.json`

Open **Window → AI Game Dev**. Choose **Custom** for a local server or **Cloud → Authorize** for the hosted service. Click **Configure** for your client.

> Try a read-only request: “List the root objects in the active scene. Do not change anything.”

## Usage

**Talk to your agent.** Describe the result you want; the more precise, the better.

```text
Explain my scene hierarchy
Create metallic golden material and attach it to a new sphere
Find every enemy prefab without a Rigidbody and add one
```

**What your agent can do** (tools shown by default):

| Capability | Tool | Example prompt |
| --- | --- | --- |
| Scenes and GameObjects | `rql-query`, `rql-mutate` | *"List every disabled GameObject in the open scene"* |
| Assets and prefabs | `rql-query`, `rql-mutate` | *"Create a red material and assign it to all cubes"* |
| Console and Editor state | `rql-query` | *"What errors are in the console?"* |
| C# in the Editor | `csharp-exec` | *"Run C# that places 100 trees at random points on the terrain"* |
| Tests | `tests-run` | *"Run the EditMode tests and fix what fails"* |
| Screenshots | `screenshot-isolated` | *"Show me the Player model from the front"* |
| Packages and Asset Store | `package-*`, `assetstore-*` | *"Install Cinemachine"* |
| Tool list | `unity-tool-list` | *"Which tools can you use here?"* |

You do not learn RQL: the agent writes it and asks `rql-schema` for every source, type and call it needs. Measured in the Unity Editor: the same tasks took about 5× fewer prompt tokens and fewer tool calls than one-tool-per-action tools, at the same success rate ([benchmark](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/benchmark.md)). On a sandbox game world, with RQL an agent needs about 2–3 tool calls and 7–8k tokens per task at 100% success, versus 30–37 calls and 125–170k tokens at 67–91% success with plain reflection tools ([results](https://github.com/IvanMurzak/RQL/blob/main/RESULTS.md#33-rql-vs-conventional-reflection-tools)). More tools are installed but hidden until you show them. Full list: **[Default MCP tools](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/default-mcp-tools.md)** or [ai-game.dev/docs/tools](https://ai-game.dev/docs/tools).

**From the terminal** (starts a headless editor when none is running):

```bash
unity-mcp-cli rql 'objects | where name starts-with "Tree" | count'
unity-mcp-cli compile ./MyGame
unity-mcp-cli test ./MyGame --mode PlayMode
```

**Your own tool.** A class with `[AiToolType]` and a method with `[AiTool]` is all it takes:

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

Keep editor-only tools in an `Editor` folder; elsewhere wrap them in `#if UNITY_EDITOR || UNITY_MCP_RUNTIME ... #endif`, because player builds leave OhMyUnityMCP out by default. Prompts, runtime (in-game) tools and a full example: **[Custom tools and runtime](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/custom-tools.md)**.

## Client setup

The **Configure** button in the AI Game Dev window, or `unity-mcp-cli setup-mcp <agent> ./MyUnityProject`, writes these files for you (Cloud by default, local with `--transport stdio`). By hand, for a local server: set the plugin to **Custom**, take `<port>` from the window, and use the binary for your platform from `<project>/Library/mcp-server/<rid>/` (`win-x64/gamedev-mcp-server.exe`, `osx-arm64/gamedev-mcp-server`, `linux-x64/gamedev-mcp-server`, …).

<details>
<summary><b>Claude Code</b> — <code>.mcp.json</code> in the project root</summary>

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

Other agents and manual setup: [Installation guide](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/installation.md).

## Security and privacy

**Most private setup:** connection **Custom** (local server on `127.0.0.1`, no account, project data stays on your machine) with **Authorization Token** set to `token` in **Window ▸ AI Game Dev**, then **Configure** again so your agent sends the secret.

✅ **The plugin opens no port** — it connects out to the MCP server.\
✅ **Local server on loopback** — `gamedev-mcp-server` binds to `127.0.0.1` unless you set `MCP_BIND` for hosting.\
✅ **Origin checks** — browser requests with a non-allowed `Origin` are rejected (403) in every auth mode.\
✅ **Auth modes** — `none` (local default), `token` (one shared secret the agent and the plugin must both send), `oauth` (ai-game.dev account).\
✅ **Cloud relay** — a stateless relay: it routes tool calls between your agent and the Editor without inspecting or persisting their contents, and does not collect conversations, source code, project files, assets or scene data. It records MCP event metadata (event type, timing, status, session identifiers, the tool, prompt or resource name, error details), used within a rolling 90-day window ([Privacy Policy](https://ai-game.dev/legal/privacy)).\
⚠️ **Not protected** — in `none` mode any process on your machine that reaches the port can call tools, and tools run with Editor rights (`csharp-exec` runs C#). Use `token` mode on shared machines.

Server options and Docker: [MCP server and connection](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/mcp-server.md).

## Extensions

Extensions are optional UPM packages that add tools for specific Unity features.

```bash
unity-mcp-cli install-extension com.ivanmurzak.unity.mcp.cinemachine ./MyUnityProject
```

| Extension | Adds | Requires |
| --- | --- | --- |
| [Animation](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Animation/README.md) | AnimationClips and AnimatorControllers |  |
| [Cinemachine](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Cinemachine/README.md) | Virtual cameras, targets and the camera pipeline | `com.unity.cinemachine` 3.1.6+ |
| [InputSystem](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/InputSystem/README.md) | Input action assets, maps, actions and bindings | `com.unity.inputsystem` 1.8.2+ |
| [Navigation](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Navigation/README.md) | NavMesh surfaces, baking, agents and links | `com.unity.ai.navigation` 1.1.7+ |
| [ParticleSystem](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/ParticleSystem/README.md) | ParticleSystem emission, shape, curves and gradients |  |
| [ProBuilder](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/ProBuilder/README.md) | Editable meshes: shapes, extrude, bevel, materials | `com.unity.probuilder` 5.2.4+ |
| [Splines](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Splines/README.md) | Spline containers, knots and tangents | `com.unity.splines` 2.8.4+ |
| [Terrain](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Terrain/README.md) | Terrains: heightmaps, sculpting and sampling |  |
| [Tilemap](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Tilemap/README.md) | Grids and tilemaps: paint, fill and read tiles | `com.unity.2d.tilemap.extras` 3.1.3+ |
| [Timeline](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Timeline/README.md) | Timeline assets, tracks, clips and markers | `com.unity.timeline` 1.8.12+ |

Required Unity packages install with the extension. You can also install extensions from the **Extensions** section of the AI Game Dev window.

## Documentation

| Page | What is in it |
| --- | --- |
| [Installation guide](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/installation.md) | Install options, connecting an agent, manual MCP config, team settings, uninstall |
| [Benchmark](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/benchmark.md) | Unity Editor and sandbox measurements: tokens, tool calls and success with RQL tools |
| [Default MCP tools](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/default-mcp-tools.md) | Every built-in tool, RQL sources, tools removed in 1.0.0 and their RQL equivalents |
| [Custom tools and runtime](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/custom-tools.md) | Write tools and prompts; use MCP inside your game |
| [MCP server and connection](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/mcp-server.md) | Cloud and Custom modes, plugin environment variables, local server |
| [Docker deployment](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/DOCKER_DEPLOYMENT.md) | Run the MCP server in a container |
| [Disable in CI](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/ci-disable.md) | Keep the plugin out of ordinary CI test runs |
| [CLI reference](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/cli/README.md) | Every `unity-mcp-cli` command and option |
| [Development guide](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/dev/Development.md) | Repository layout, code style, tests and CI for contributors |

## License

**Free for game development, commercial games included.** The plugin is [Apache-2.0](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/LICENSE). It uses [RQL](https://github.com/IvanMurzak/RQL) and [Code-Exec](https://github.com/IvanMurzak/Code-Exec), licensed under PolyForm Shield 1.0.0: that license restricts only companies that build competing AI tools for game development. Game developers can use everything freely.
