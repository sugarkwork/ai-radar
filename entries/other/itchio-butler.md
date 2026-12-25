---
name: "butler"
genre: "other"
url: "https://github.com/itchio/butler"
repo: "itchio/butler"
stars: 1028
forks: 85
open_issues: 90
size_kb: 34019
language: "Go"
created: "2015-10-23"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 46
commits_90d: 85
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/0xclayo/status/2136224403314577531"]
fetched_at: "2026-12-25T08:00:03.563502+00:00"
---

# butler

## 出来ること

- itch.io向けのビルド配信CLI。READMEではbutlerdがitchアプリのライブラリ、ダウンロード、更新の管理に使われると説明している。API型定義からGoコード、JSON仕様、API文書を生成するgenerousも含む。

## 目的・背景

- ゲームのビルド配信と管理に利用するツール。READMEには差分パッチ処理、アーカイブ展開、ファイル整合性検証などを担うパッケージの構成が記載されている。

## 依存関係

- READMEではsevenzip-goがlibc7zipに動的リンクすると説明されている。wharfは差分処理、hushはインストール記録とマニフェスト、boarは複数形式のアーカイブ展開を担当する。全依存関係の導入条件はREADMEの提示範囲では不明。

## 実行条件

- APIコード生成にはGoの実行環境を使用し、butlerリポジトリ内でコマンドを実行する。Goの必要バージョンと対応OSの一覧は提示されたREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- butlerのAPI型定義を変更した後、リポジトリのルートで `go run ./butlerd/generous godocs` を実行する。生成された `butlerd/messages/messages.go`、`butlerd/generous/spec/butlerd.json`、`butlerd/generous/docs/README.md` を変更内容とともにコミットする。

## 変更履歴

- 2026-12-25: 初回登録
