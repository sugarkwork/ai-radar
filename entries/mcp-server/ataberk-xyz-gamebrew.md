---
name: "Gamebrew"
genre: "mcp-server"
url: "https://github.com/ataberk-xyz/Gamebrew"
repo: "ataberk-xyz/Gamebrew"
license: "MIT"
stars: 4
language: "C#"
created: "2026-07-09"
updated: "2026-07-09"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 143
archived: false
flags: ["unverified"]
risk_notes: "READMEで記載された機能・手順の独立した実機検証は未実施。READMEの提示が途中で終わっているため、Node.jsの必要版以外の依存関係詳細、利用条件の全容、実行条件の残りは確認できていない。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137534032216719417"]
fetched_at: "2026-12-29T04:04:26.945230+00:00"
---

# Gamebrew

## 出来ること

- READMEによると、Unity Editor上で動作中のゲームに対し、プレイヤー移動、NavMeshによる名前指定オブジェクトへの移動、カメラ操作、PNGキャプチャ、シーン階層と実行時コンポーネント値の取得、Play ModeでのInput System入力、EditModeテスト実行、コンパイル確認をエージェントから行える。複数エージェント向けに、Editorを共有しながら順番に操作するlease dispatcherも用意されている。

## 目的・背景

- Unity開発中のゲームをAIエージェントに操作・観察させ、開発ループ内でプレイテストを行うためのUnity MCP。READMEは、クラウドサービスやアカウントを使わずlocalhostで接続すると説明している。機能や有用性の説明はREADME記載であり、独立した実機検証ではない。

## 依存関係

- READMEで確認できたUnity側のUPM依存はInput System（com.unity.inputsystem）とNewtonsoft Json（com.unity.nuget.newtonsoft-json）。Node MCPサーバーはNode.js 18以上の表示がREADME冒頭にある。後続の依存関係一覧は提示テキストに含まれず確認できていない。

## 実行条件

- README冒頭のバッジはUnity 6、Node.js 18以上を示す。Unity側はunity-package/をプロジェクトへコピーし、Input SystemとNewtonsoft Jsonを導入する。Input Systemを使う場合、Active Input HandlingをInput SystemまたはBothに設定する。MCPサーバー側はmcpディレクトリでnpm installし、クライアントをmcp/src/index.mjsへ接続する。READMEの後半にある詳細条件は提示テキストから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartでは、(1) unity-package/をUnityプロジェクトへコピーして必要なUPMパッケージを入れ、Tools → Unity Bridge → Startを選ぶ、(2) mcpディレクトリでnpm installし、MCPクライアントをmcp/src/index.mjsへ設定する、(3) Play Modeに入り、mcp/browse.shからplay.navTo、play.orbitView、captureなどを実行する。コマンド例やクライアント設定の詳細はREADME記載を参照。

## 変更履歴

- 2026-12-29: 初回登録
