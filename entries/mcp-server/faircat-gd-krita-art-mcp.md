---
name: "krita-art-mcp"
genre: "mcp-server"
url: "https://github.com/FairCat-GD/krita-art-mcp"
repo: "FairCat-GD/krita-art-mcp"
license: "GPL-3.0"
stars: 3
language: "Python"
created: "2026-10-23"
updated: "2026-11-17"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 7832
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2137162328554516952"]
fetched_at: "2026-12-27T20:04:49.406114+00:00"
---

# krita-art-mcp

## 出来ること

- READMEによると、Krita MCPサーバーとプラグインが連携してKritaのブラシで描画する。作業コピー上で既存レイヤーを保護し、レイヤーやグループの複製・移動・整理・削除、変形、マスク、比較表示、別のKRAまたはORAへの保存に対応すると説明されている。README記載のv0.32.1は25ツール。描画がペイントらしく見えるかは利用者が判断する仕様。

## 目的・背景

- READMEでは、ピクセルアートではない2Dゲーム用ペイント素材を対象とし、AIエージェントからKritaのブラシエンジンを利用するMCPサーバー／プラグインとして説明されている。

## 依存関係

- README記載の要件はuv、git、Krita 5.3.x。uvはサーバー用Python 3.12とプラグインテスト用Python 3.10をインストールすると記載。Kritaは英語UIで累積Undoを無効にする必要がある。

## 実行条件

- READMEはmacOSを要件とし、Apple Silicon上のKrita 5.3.4でテストしたと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、v0.32.1タグをcloneしてリポジトリへ移動し、`uv run krita-art-mcp install-plugin`を実行する。Kritaを再起動してPython Plugin ManagerでKrita Art MCP Bridgeを有効化し、再度再起動する。エージェントが使えるフォルダーを`uv run krita-art-mcp roots add /path/to/your/art`で許可し、`uv run krita-art-mcp doctor`で設定を確認する。その後MCPクライアントにサーバーを登録し、エージェントに`krita_server_info`を呼び出させる。

## 変更履歴

- 2026-12-27: 初回登録
