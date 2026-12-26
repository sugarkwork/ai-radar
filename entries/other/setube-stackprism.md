---
name: "StackPrism"
genre: "other"
url: "https://github.com/setube/stackprism"
repo: "setube/stackprism"
license: "MIT"
stars: 1323
language: "TypeScript"
created: "2026-05-08"
updated: "2026-12-08"
forks: 105
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 33
size_kb: 18820
archived: false
flags: ["unverified"]
risk_notes: "検出結果は手がかりであり、READMEはバックエンド検出が網羅的でないこと、単独の偽装ヘッダーは検出できないことを説明している。初回インストール後はヘッダー取得のためページ再読み込みが必要。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/bkdgiffug/status/2132960643443462524"]
fetched_at: "2026-12-26T08:02:55.254815+00:00"
---

# StackPrism

## 出来ること

- Webページのフロントエンド、バックエンド、CDN・ホスティング、CMS、解析・広告、セキュリティ関連などの技術スタックを検出し、カテゴリ別に表示する。DOMやリソースURL等に加え、レスポンスヘッダーとユーザー操作後に読み込まれる動的リソースも検出対象。技術名から公式サイトへ移動できる。

## 目的・背景

- READMEでは、HTMLのリソースURLだけを調べる方式に対し、4つの独立した検出経路を並行利用し、結果を統合・重複排除すると説明している。誤検出対策として偽装ヘッダー、自己参照検出、曖昧な一致の抑制を挙げる。

## 依存関係

- ソースからビルドする場合はBunを使い、READMEの手順は `bun install` の後にビルドを実行する。

## 実行条件

- Manifest V3のブラウザー拡張機能。Chrome、Edge、Firefoxに対応。開発者モードでビルド成果物を読み込む手順がREADMEに記載されている。ポップアップと設定画面は9言語で、日本語を含む。

対応言語: UIのポップアップと設定画面は中国語（簡体字・繁体字）、日本語、フランス語、ドイツ語、ポルトガル語、イタリア語、チェコ語、ポーランド語の9言語。ブラウザーのロケールで自動選択でき、手動切替も可能。（出典: https://github.com/setube/stackprism）
日本語対応: 日本語対応あり。ポップアップと設定ページで利用可能。（出典: https://github.com/setube/stackprism）

## 最短手順

- リポジトリを取得し、`bun install`、`bun run build`（Chrome / Edge）または `bun run build:firefox` を実行する。Chrome / Edgeでは `chrome://extensions` または `edge://extensions` で開発者モードを有効にして `dist/` を読み込む。Firefoxでは `about:debugging#/runtime/this-firefox` から `dist-firefox/manifest.json` を一時アドオンとして読み込む。初回はレスポンスヘッダーを観測できるようページを再読み込みする。

## 変更履歴

- 2026-12-26: 初回登録
