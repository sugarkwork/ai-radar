---
name: "Roblox Studio MCP"
genre: "mcp-server"
url: "https://github.com/Chrrxs/robloxstudio-mcp"
repo: "Chrrxs/robloxstudio-mcp"
license: "MIT"
stars: 460
language: "Lua"
created: "2026-05-23"
updated: "2026-12-19"
forks: 59
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 65
size_kb: 4182
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、Experience設定変更など一部機能にOpen Cloud APIキーが必要とされ、エージェントはキーに付与された権限を利用できると説明されている。利用時は必要なスコープに限定すること。機能の実用性・再現性は独立確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2131263962922529224"]
fetched_at: "2026-12-27T21:10:21.410226+00:00"
---

# Roblox Studio MCP

## 出来ること

- READMEによると、Roblox Studioの編集・実行コンテキストでLuauを実行し、プロパティやスクリプトを編集できます。ソロ／複数クライアントのプレイテスト、ログ・スクリーンショット・プロファイラ・メモリ情報の取得、Creator Storeアセットの検索・検査・挿入にも対応すると説明されています。Experience設定や収益化項目の管理、Roblox APIドキュメント取得機能も記載されています。これらはREADME上の機能説明で、独立した動作確認結果ではありません。

## 目的・背景

- コーディングエージェントをRoblox Studioへ接続し、Studio内の編集、実行、プレイテスト、診断を扱うMCPサーバーとして案内されています。投稿の「話すだけでゲームを作れる」という効果はREADMEだけでは確認できないため、ここでは主張しません。

## 依存関係

- READMEの導入例はnpmパッケージを`npx -y`で起動し、`--auto-install-plugin`で対応するStudioプラグインを自動導入します。Experience設定・収益化管理にはOpen Cloud APIキーが必要です。動画録画にはWindowsまたはWSLとFFmpeg 8以降が必要と記載されています。

## 実行条件

- 導入または更新後はRoblox Studioを完全終了して再起動し、プラグインにConnectedと表示されることを確認する手順です。ネイティブLinuxではStudioをWine上で動かす設定がREADMEに記載されています。動画録画の条件はWindowsまたはWSLとFFmpeg 8以降です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude CodeではREADME記載のコマンド `claude mcp add robloxstudio -- npx -y @chrrxs/robloxstudio-mcp@latest --auto-install-plugin` でMCPサーバーを追加します。その後Studioを完全終了して再起動し、プラグインがConnectedと表示されることを確認します。

## 変更履歴

- 2026-12-27: 初回登録
