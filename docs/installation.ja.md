[English](installation.md) | [中文](installation.zh-CN.md) | <b>日本語</b> | [Español](installation.es.md) | [فارسی](installation.fa.md) | [हिन्दी](installation.hi.md) | [العربية](installation.ar.md)

# インストールガイド

Unity-MCP (Ivan Murzak) を基に Unity 2021.3 対応を維持するフォークです。パッケージ ID は `com.ivanmurzak.unity.mcp` のままです。2021.3 ではマテリアルバリアントと Prefab から削除された子の情報は取得できません。

## 要件

- **OhMyUnityMCP: Unity 2021.3+**
- **スペースを含まない**プロジェクトパス。パスにスペースが含まれていると、プラグインは起動時にエラーをログに出力します。
  - ✅ `C:/MyProjects/MyProject`
  - ❌ `C:/My Projects/MyProject`
- CLI を使う場合: [Node.js](https://nodejs.org/) 22.14 以降。

## 1. プラグインをインストールする

### OhMyUnityMCP

Git をインストールし、空白を含まないプロジェクトパスを使います。**Window → Package Manager → + → Add package from git URL** に次の URL を貼り付けます。

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp#main
```

ローカルの場合は **Add package from disk** で次のファイルを選択します： `Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp/package.json`

OhMyUnityMCP のインストールには、この Git URL またはローカルソースを使用してください。OpenUPM と npm 版 CLI の既定のインストール先は上流の Unity-MCP です。

## 2. AI エージェントを選ぶ

必要なエージェントは 1 つだけで、それが作業に使うチャットウィンドウになります。エージェントは Skills、または実行中に更新される MCP ツールをサポートしている必要があります。Claude Code を推奨します。AI Game Developer ウィンドウと `unity-mcp-cli setup-mcp` は、Claude Code、Claude Desktop、Codex、Cursor、Gemini、GitHub Copilot (CLI、VS Code、Visual Studio)、Antigravity、Cline、Open Code、Rider (Junie)、Unity AI などの設定を自動で書き出します。完全な一覧は `unity-mcp-cli setup-mcp --list` で表示できます。その他の MCP クライアントも、ウィンドウに表示される JSON 設定で動作します。

## 3. エージェントを接続する

### 自動

1. Unity でプロジェクトを開きます。
2. **Window ▸ AI Game Dev** を開きます。
3. Skills の **Auto-generate** (推奨) をクリックするか、エージェント用に MCP の **Configure** をクリックします。

![AI Game Developer window](img/ai-connector-window.gif)

ターミナルから同じことを行う場合:

```bash
unity-mcp-cli setup-skills claude-code ./MyUnityProject
unity-mcp-cli setup-mcp claude-code ./MyUnityProject             # http (default)
unity-mcp-cli setup-mcp cursor ./MyUnityProject --transport stdio
```

### 手動

エージェントが一覧にない場合は、AI Game Developer ウィンドウに表示される JSON をそのエージェントの MCP 設定にコピーしてください。

自身のコマンドラインからサーバーを追加するエージェントの場合は、ローカルサーバーを起動する `<command>` を組み立てます (Custom モード)。`<unityProjectPath>` をプロジェクトのフルパスに、`<port>` を AI Game Developer ウィンドウに表示されるポートに置き換えてください:

| プラットフォーム | `<command>` |
| --- | --- |
| Windows x64 | `"<unityProjectPath>/Library/mcp-server/win-x64/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| Windows x86 | `"<unityProjectPath>/Library/mcp-server/win-x86/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| Windows arm64 | `"<unityProjectPath>/Library/mcp-server/win-arm64/gamedev-mcp-server.exe" port=<port> client-transport=stdio` |
| macOS Apple Silicon | `"<unityProjectPath>/Library/mcp-server/osx-arm64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| macOS Intel | `"<unityProjectPath>/Library/mcp-server/osx-x64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| Linux x64 | `"<unityProjectPath>/Library/mcp-server/linux-x64/gamedev-mcp-server" port=<port> client-transport=stdio` |
| Linux arm64 | `"<unityProjectPath>/Library/mcp-server/linux-arm64/gamedev-mcp-server" port=<port> client-transport=stdio` |

次にそれを追加します:

```bash
claude mcp add ai-game-developer <command>    # Claude Code
gemini mcp add ai-game-developer <command>    # Gemini CLI
```

GitHub Copilot CLI: `copilot` を実行し、`/mcp add` でサーバー名 `ai-game-developer`、タイプ `local`、そして上記の `<command>` を指定します。

> VS Code で Copilot を使う場合は、**Agent** モードが有効になっていることを確認してください。

## チーム設定: 更新通知

本リポジトリの `main` から Git で導入した場合は、**Tools ▸ AI Game Developer ▸ Updates ▸ Update OhMyUnityMCP** で更新できます。Git のリビジョンを固定した場合は、Package Manager で該当する Git URL を追加します。ローカル導入の場合はチェックアウトを更新します。OpenUPM 版に置き換わった場合は手順 1 の Git URL を再度追加してください。

OpenUPM から直接導入したプラグインは、新しいバージョンがあると Editor 起動時に更新ポップアップを表示します。*"Do not show again"* はユーザーごとの設定です。**チーム全体**でポップアップをオフにするには、**Edit ▸ Project Settings ▸ AI Game Developer** を開き、*"Disable update notifications for the entire team"* を有効にします。この設定は `ProjectSettings/AI-Game-Developer-UpdateSettings.asset` に保存されるので、そのファイルをコミットしてください。同じトグルは **Tools ▸ AI Game Developer ▸ Updates ▸ Disable Update Notifications (Team)** にもあります。

## アンインストール

1. **Window ▸ Package Manager** を開き、**AI Game Developer — MCP** を選択して **Remove** をクリックします (または `unity-mcp-cli remove-plugin ./MyUnityProject` を実行します)。
2. Unity を閉じてから、`Assets/Plugins/NuGet` フォルダーとその `Assets/Plugins/NuGet.meta` ファイルを削除します。

## 次へ

- [デフォルト MCP ツール](default-mcp-tools.ja.md)
- [カスタムツールとランタイム](custom-tools.ja.md)
- [MCP サーバーと接続](mcp-server.ja.md)
