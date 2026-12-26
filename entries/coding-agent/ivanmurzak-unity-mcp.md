---
name: "Unity-MCP（AI Game Developer for Unity）"
genre: "coding-agent"
url: "https://github.com/IvanMurzak/Unity-MCP"
repo: "IvanMurzak/Unity-MCP"
license: "Apache-2.0"
stars: 4896
language: "C#"
created: "2025-04-02"
updated: "2026-12-26"
forks: 439
open_issues: 77
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 313924
archived: false
flags: ["unverified"]
risk_notes: "投稿では2.2.1の機能として説明されていますが、添付README本文だけではその版固有の挙動や投稿記載の画面操作手順を確認できません。投稿者が述べる機能・ワークフローとして扱い、独立した動作確認とは区別してください。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Maxdkhye/status/2136799647956156865"]
fetched_at: "2026-12-26T16:02:15.479245+00:00"
---

# Unity-MCP（AI Game Developer for Unity）

## 出来ること

- Unity EditorにMCP経由でAIエージェントを接続し、シーン、Prefab、アセット、C#コードを読み書きし、テスト実行やスクリーンショット取得を行うツールとしてREADMEに記載されています。実行中のビルド内でツールを呼ぶ機能や、CLI、Skills生成にも対応するとREADMEは説明しています。投稿者は、Codex・Claude Code・Cursorなどから操作できること、コンソール確認やゲームオブジェクト検査もできることを紹介しています。

## 目的・背景

- 投稿者は、コードのコンパイル成功だけではゲームの不具合（重複取得、死亡後の攻撃、シーン再読込後のデータなど）を捉えきれないとして、再実行できる受け入れテストをAI開発に組み込む手順を紹介しています。これは投稿者の説明であり、記載された不具合検出効果を独立に実測したものではありません。

## 依存関係

- Unity 2022.3以降が必要です。READMEでは、ローカル接続はアカウント不要で、プラグインがGameDev-MCP-Serverを127.0.0.1で起動するか、自分でホストしたサーバーを使う構成として説明されています。Cloud接続ではai-game.devへのサインインが必要と記載されています。

## 実行条件

- READMEはWindows、macOS、Linuxをサポート対象として記載しています。ローカル接続はオフライン利用の選択肢として説明されています。投稿者はUnity 2022.3以降、プロジェクトコードのApache-2.0ライセンス、AIモデル呼び出し費用は別途と述べています。

対応言語: READMEに中文、日本語、スペイン語、ペルシア語、ヒンディー語、アラビア語版を掲載（これはREADMEの言語一覧であり、AI機能の対応言語を示すものではない）。（出典: https://github.com/IvanMurzak/Unity-MCP）
日本語対応: READMEの日本語版が案内されている。AI機能が日本語の入力・出力に対応するかは、添付READMEでは確認できない。（出典: https://github.com/IvanMurzak/Unity-MCP）

## 最短手順

- 投稿者の紹介手順：GitHub Releasesから公式インストーラーを取得してUnityプロジェクトへインポートし、Window → AI Game DevでCustomローカル接続を選択、Token認証を有効化してAIコーディングツールを設定します。その後、金貨の重複取得時にスコアが一度だけ加算されることを検証するPlayModeテストを作成・実行し、失敗を確認してから修正・再検証するようAIに指示します。投稿者はテストを残して再利用する運用を勧めています。READMEのQuick startもUnity 2022.3以降と.unitypackageのインポートを案内しています。投稿手順の版固有の画面や設定は添付README本文から確認できていません。

## 変更履歴

- 2026-12-26: 初回登録
