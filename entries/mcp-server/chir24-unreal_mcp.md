---
name: "EngineWire"
genre: "mcp-server"
url: "https://github.com/ChiR24/Unreal_mcp"
repo: "ChiR24/Unreal_mcp"
license: "MIT"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿の安定版UE対応範囲は5.0〜5.8だが、READMEはUE 5.0〜5.9と記載。投稿の記述とREADMEの版・時点の対応は確定できない。 投稿では安定版の対応範囲をUE 5.0〜5.8としていますが、READMEはUE 5.0〜5.9と記載しています。READMEではstable release 0.6.0と説明されているため、投稿の対象バージョンまたは対応範囲は確定できません。投稿の「400超」はREADMEの0.6.0の453 capabilitiesと矛盾しませんが、READMEはdevの全体を750超とも記載しており、版による差があります。"
stars: 1119
forks: 190
open_issues: 6
size_kb: 200105
language: "C++"
created: "2025-09-07"
updated: "2026-12-22"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Maxdkhye/status/2135258302292627495"]
fetched_at: "2026-12-22T08:42:38.896228+00:00"
---

# EngineWire

## 出来ること

- READMEによると、EngineWireはUnreal Editor内で動くネイティブC++プラグインで、MCP経由でエディタを操作します。レベルやアクター、Blueprint、UI、マテリアル、エフェクト、ゲームプレイ機能などを扱い、Play-In-Editorでの入力、スクリーンショット、ログ確認なども案内されています。これらはREADMEの機能説明であり、独立した動作確認ではありません。

## 目的・背景

- READMEでは、MCPクライアントが実行中のUnreal Editorへ接続し、自然語で必要な操作能力を検索して使う構成を説明しています。投稿の「400超」はstable 0.6.0の453 capabilitiesというREADMEの説明と整合します。

## 依存関係

- READMEではUnreal Engine 5.0〜5.9が必要とされています。Fabからプラグインを導入する方法には追加のコンパイラは不要と記載されています。stdio経由の接続ではNode.js 20.19以降が必要です。

## 実行条件

- READMEによると、プラグインはUnreal Editor内でMCPサーバーを提供します。Native HTTP接続ではNode.jsは不要です。stdio接続ではNode.jsのローカルプロキシを使います。既定では127.0.0.1で待ち受け、プロジェクトのcapability tokenを要求します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、Epic Games LauncherのUnreal Engine › Library › Fab LibraryからEngineWireを該当エンジン版へインストールし、プロジェクトを開いてEdit › PluginsでEngineWireを有効にしてEditorを再起動します。READMEはFabからの導入ならコンパイラ不要としています。

## 変更履歴

- 2026-12-22: 初回登録
