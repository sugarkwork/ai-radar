---
name: "Gua"
genre: "mcp-server"
url: "https://github.com/gua-project/gua"
repo: "gua-project/gua"
license: "MIT"
stars: 31
language: "C#"
created: "2026-06-26"
updated: "2026-12-24"
forks: 4
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 4845
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Maxdkhye/status/2135978966011830681"]
fetched_at: "2026-12-24T06:45:34.819034+00:00"
---

# Gua

## 出来ること

- 実行中のGodot 4.7／Unity 6ゲームで、ID・役割・テキスト・状態などを使ってUI要素を見つけ、操作し、状態やスクリーンショットを検証できる。操作の記録・再実行、画像比較、ログ確認にも対応するとREADMEに記載されている。MCPを使ってAIエージェントを接続し、ゲームを実行したまま変更を確認できる。

## 目的・背景

- READMEでは、画面座標や画像認識に頼らず、実行中ゲームのUIをSemantic UI Treeとして公開するランタイム自動化プロトコルと説明されている。通常のControlや標準UI要素は自動収集される。カスタムメニューやオーバーレイなどは、任意のプロバイダーによる追加対応が必要な場合がある。

## 依存関係

- GodotではGDScriptアドオンとGDExtensionが推奨されている。Unityではランタイムアダプターと、必要に応じて外部NUnitテストホストを利用する。AIエージェント接続にはネイティブゲーム向けのgui-mcpが記載されている。READMEに記載された範囲を超える依存関係は確認していない。

## 実行条件

- Godot 4.7、またはUnity 6000.5以降のMonoが対象。UnityはWindows x64、Linux x64、Intel／Apple Silicon Macに対応し、IL2CPP、Unity IMGUI、EditorWindow自動化には対応しないとREADMEにある。ローカルテストはGua Cloudアカウントなしで実行可能。ソースビルドではShipping構成がリモート自動化を含まないため、利用時はDevelopment/Editor、QA Release、AI Playerのいずれかを選び、ビルド時に機能を有効化する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のQuick Startを参照してローカルテストを設定する。ゲーム側に対応する統合を追加し、開発用ゲームを起動したうえで、ネイティブゲームではgui-mcpをMCP対応エージェントに接続する。UIツリーから対象を特定し、操作後の状態、ログ、スクリーンショットを確認する。具体的なセットアップ手順はREADMEのQuick Startに案内されている。

## 変更履歴

- 2026-12-24: 初回登録
