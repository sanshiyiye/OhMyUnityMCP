# OhMyUnityMCP

[中文](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/README.md) · [English](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.en.md) · **日本語** · [Español](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.es.md) · [فارسی](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.fa.md) · [हिन्दी](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.hi.md) · [العربية](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/docs/README.ar.md)

AI アシスタントから Unity のシーンを調べ、Prefab の参照切れを探し、EditMode テストを実行できます。

`[AiTool]` でプロジェクト固有の C# メソッドをツールとして公開できます。このリポジトリには Unity プラグインと CLI があり、ローカル接続には共有の [GameDev-MCP-Server](https://github.com/IvanMurzak/GameDev-MCP-Server) を使います。

[IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP) を基に Unity 2021.3 対応を維持するフォークです。パッケージ ID は `com.ivanmurzak.unity.mcp` のままです。2021.3 ではマテリアルバリアントと Prefab から削除された子の情報は取得できません。

## クイックスタート

Git をインストールし、空白を含まないプロジェクトパスを使います。**Window → Package Manager → + → Add package from git URL** に次の URL を貼り付けます。

```text
https://github.com/sanshiyiye/OhMyUnityMCP.git?path=/Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp#codex/unity-2021.3-compatibility
```

ローカルの場合は **Add package from disk** で次のファイルを選択します： `Unity-MCP-Plugin/Packages/com.ivanmurzak.unity.mcp/package.json`

**Window → AI Game Dev** でローカルなら **Custom**、クラウドなら **Cloud → Authorize** を選び、クライアントの **Configure** を押します。

> 「現在のシーンのルートオブジェクトを変更せずに一覧にして」と依頼して接続を確認します。

## 使い方

**エージェントと話す。** 欲しい結果を説明してください。具体的なほど良い結果になります。

```text
シーンの階層を説明して
金属的な金色のマテリアルを作り、新しい球に割り当てて
Rigidbody のない敵プレハブをすべて探して Rigidbody を追加して
```

**エージェントにできること**(既定で表示されるツール):

| 機能 | ツール | プロンプトの例 |
| --- | --- | --- |
| シーンと GameObject | `rql-query`、`rql-mutate` | *「開いているシーンで無効になっている GameObject をすべて一覧にして」* |
| アセットとプレハブ | `rql-query`、`rql-mutate` | *「赤いマテリアルを作って、すべての立方体に割り当てて」* |
| コンソールとエディターの状態 | `rql-query` | *「コンソールにどんなエラーが出ている?」* |
| エディターでの C# | `csharp-exec` | *「テレイン上のランダムな位置に木を 100 本配置する C# を実行して」* |
| テスト | `tests-run` | *「EditMode テストを実行して、失敗したものを修正して」* |
| スクリーンショット | `screenshot-isolated` | *「Player モデルを正面から見せて」* |
| パッケージと Asset Store | `package-*`、`assetstore-*` | *「Cinemachine をインストールして」* |
| ツール一覧 | `unity-tool-list` | *「ここで使えるツールは?」* |

RQL を覚える必要はありません。エージェントが RQL を書き、必要なソース、型、呼び出しごとに `rql-schema` に問い合わせます。Unity エディターで計測したところ、同じタスクで、操作ごとに 1 つのツールを使う場合に比べてプロンプトトークンは約 5 分の 1、ツール呼び出しも少なく、成功率は同じでした([ベンチマーク](benchmark.ja.md))。サンドボックスのゲームワールドでは、RQL を使うエージェントはタスクあたり約 2〜3 回のツール呼び出しと 7〜8k トークンで成功率 100% でした。単純なリフレクションツールでは 30〜37 回の呼び出しと 125〜170k トークンが必要で、成功率は 67〜91% でした([結果](https://github.com/IvanMurzak/RQL/blob/main/RESULTS.md#33-rql-vs-conventional-reflection-tools))。ほかのツールもインストール済みですが、表示するまで隠れています。全一覧: **[既定の MCP ツール](default-mcp-tools.ja.md)** または [ai-game.dev/docs/tools](https://ai-game.dev/docs/tools)。

**ターミナルから**(エディターが起動していなければヘッドレスで起動します):

```bash
unity-mcp-cli rql 'objects | where name starts-with "Tree" | count'
unity-mcp-cli compile ./MyGame
unity-mcp-cli test ./MyGame --mode PlayMode
```

**独自ツール。** `[AiToolType]` を付けたクラスと `[AiTool]` を付けたメソッドだけで作れます:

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

Editor 専用のツールは `Editor` フォルダーに置き、それ以外の場所では `#if UNITY_EDITOR || UNITY_MCP_RUNTIME ... #endif` で囲んでください (プレイヤービルドにはデフォルトで OhMyUnityMCP が含まれません)。プロンプト、ランタイム(ゲーム内)ツール、完全な例: **[独自ツールとランタイム](custom-tools.ja.md)**。

## クライアント設定

AI Game Dev ウィンドウの **Configure** ボタン、または `unity-mcp-cli setup-mcp <agent> ./MyUnityProject` が、これらのファイルを書き込みます(既定は Cloud、`--transport stdio` でローカル)。ローカルサーバー用に手動で設定する場合: プラグインを **Custom** にし、ウィンドウで `<port>` を確認し、`<project>/Library/mcp-server/<rid>/` にあるお使いのプラットフォーム用のバイナリを使います(`win-x64/gamedev-mcp-server.exe`、`osx-arm64/gamedev-mcp-server`、`linux-x64/gamedev-mcp-server` など)。

<details>
<summary><b>Claude Code</b> — プロジェクトルートの <code>.mcp.json</code></summary>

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

その他のエージェントと手動設定: [インストールガイド](installation.ja.md)。

## セキュリティとプライバシー

**最もプライベートな構成:** 接続を **Custom** にし(`127.0.0.1` 上のローカルサーバー、アカウント不要、プロジェクトのデータはあなたのマシンから出ません)、**Window ▸ AI Game Dev** で **Authorization Token** を `token` に設定してから、エージェントがシークレットを送信するようもう一度 **Configure** を押します。

✅ **プラグインはポートを開きません** — プラグインから MCP サーバーへ外向きに接続します。\
✅ **ローカルサーバーはループバック上** — ホスティング用に `MCP_BIND` を設定しない限り、`gamedev-mcp-server` は `127.0.0.1` にバインドします。\
✅ **オリジンチェック** — 許可されていない `Origin` を持つブラウザからのリクエストは、どの認証モードでも拒否されます(403)。\
✅ **認証モード** — `none`(ローカルの既定)、`token`(エージェントとプラグインの両方が送信する必要がある共有シークレット 1 つ)、`oauth`(ai-game.dev アカウント)。\
✅ **Cloud リレー** — ステートレスなリレーです。エージェントとエディターの間でツール呼び出しを中継しますが、その内容を検査も永続化もせず、会話、ソースコード、プロジェクトファイル、アセット、シーンデータも収集しません。記録するのは MCP イベントのメタデータ(イベントの種類、タイミング、ステータス、セッション識別子、ツール・プロンプト・リソースの名前、エラーの詳細)で、ローリング方式の 90 日間の期間内で使用されます([プライバシーポリシー](https://ai-game.dev/legal/privacy))。\
⚠️ **保護されないもの** — `none` モードでは、ポートに到達できるマシン上のどのプロセスもツールを呼び出せ、ツールはエディターの権限で実行されます(`csharp-exec` は C# を実行します)。共有マシンでは `token` モードを使ってください。

サーバーのオプションと Docker: [MCP サーバーと接続](mcp-server.ja.md)。

## 拡張

拡張は、特定の Unity 機能向けのツールを追加するオプションの UPM パッケージです。

```bash
unity-mcp-cli install-extension com.ivanmurzak.unity.mcp.cinemachine ./MyUnityProject
```

| 拡張 | 追加されるもの | 必要なもの |
| --- | --- | --- |
| [Animation](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Animation/README.md) | AnimationClip と AnimatorController |  |
| [Cinemachine](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Cinemachine/README.md) | バーチャルカメラ、ターゲット、カメラパイプライン | `com.unity.cinemachine` 3.1.6+ |
| [InputSystem](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/InputSystem/README.md) | 入力アクションアセット、マップ、アクション、バインディング | `com.unity.inputsystem` 1.8.2+ |
| [Navigation](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Navigation/README.md) | NavMesh サーフェス、ベイク、エージェント、リンク | `com.unity.ai.navigation` 1.1.7+ |
| [ParticleSystem](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/ParticleSystem/README.md) | ParticleSystem の放出、形状、カーブ、グラデーション |  |
| [ProBuilder](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/ProBuilder/README.md) | 編集可能メッシュ: 形状、押し出し、ベベル、マテリアル | `com.unity.probuilder` 5.2.4+ |
| [Splines](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Splines/README.md) | スプラインコンテナ、ノット、タンジェント | `com.unity.splines` 2.8.4+ |
| [Terrain](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Terrain/README.md) | テレイン: ハイトマップ、スカルプト、サンプリング |  |
| [Tilemap](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Tilemap/README.md) | Grid と Tilemap: タイルの描画、塗りつぶし、読み取り | `com.unity.2d.tilemap.extras` 3.1.3+ |
| [Timeline](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/extensions/Timeline/README.md) | Timeline アセット、トラック、クリップ、マーカー | `com.unity.timeline` 1.8.12+ |

必要な Unity パッケージは拡張と一緒にインストールされます。AI Game Dev ウィンドウの **Extensions** セクションからもインストールできます。

## ドキュメント

| ページ | 内容 |
| --- | --- |
| [インストールガイド](installation.ja.md) | インストール方法、エージェントの接続、手動 MCP 設定、チーム設定、アンインストール |
| [ベンチマーク](benchmark.ja.md) | Unity エディターとサンドボックスでの計測: RQL ツールを使った場合のトークン、ツール呼び出し、成功率 |
| [既定の MCP ツール](default-mcp-tools.ja.md) | すべての組み込みツール、RQL ソース、1.0.0 で削除されたツールと RQL での置き換え |
| [独自ツールとランタイム](custom-tools.ja.md) | ツールとプロンプトを書く。ゲーム内で MCP を使う |
| [MCP サーバーと接続](mcp-server.ja.md) | Cloud / Custom モード、プラグインの環境変数、ローカルサーバー |
| [Docker デプロイ](DOCKER_DEPLOYMENT.ja.md) | MCP サーバーをコンテナで実行 |
| [CI で無効化](ci-disable.ja.md) | 通常の CI テスト実行からプラグインを外す |
| [CLI リファレンス](../cli/docs/README.ja.md) | `unity-mcp-cli` のすべてのコマンドとオプション |
| [開発ガイド](dev/Development.ja.md) | コントリビューター向け: リポジトリ構成、コードスタイル、テスト、CI |

## ライセンス

**ゲーム開発には無料で使えます。商用ゲームも含みます。** プラグインは [Apache-2.0](https://github.com/sanshiyiye/OhMyUnityMCP/blob/codex/unity-2021.3-compatibility/LICENSE) です。[RQL](https://github.com/IvanMurzak/RQL) と [Code-Exec](https://github.com/IvanMurzak/Code-Exec) を使用しており、これらは PolyForm Shield 1.0.0 でライセンスされています。このライセンスが制限するのは、ゲーム開発向けの競合 AI ツールを作る企業だけです。ゲーム開発者はすべてを自由に使えます。
