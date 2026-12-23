---
name: "Obsidian Hider"
genre: "other"
url: "https://github.com/kepano/obsidian-hider"
repo: "kepano/obsidian-hider"
flags: ["unverified"]
risk_notes: "CSSテーマがHiderの設定を上書きする場合がある。対応OS、Obsidianの最低バージョン、導入手順はREADMEに記載がない。"
stars: 607
forks: 27
open_issues: 2
size_kb: 132
language: "TypeScript"
created: "2020-11-14"
updated: "2026-08-06"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135527808617304109"]
fetched_at: "2026-12-23T12:38:32.040345+00:00"
---

# Obsidian Hider

## 出来ること

- Obsidianのリボン、タブバー、ステータスバー、保管庫名、スクロールバー、検索候補、検索一致数、ツールチップ、入力欄の説明、閲覧ビューのメタデータを非表示にできる。リボン、タブバー、ステータスバーはホットキーに割り当てられる。

## 目的・背景

- Obsidianの表示要素を選択的に隠し、画面を整理するプラグイン。設定を有効にするとbody要素に対応するCSSクラスを付与する。

## 依存関係

- Obsidian用プラグイン。追加の依存関係はREADMEに記載されていない。

## 実行条件

- CSSテーマによっては表示設定が上書きされる。テーマ側では.hider-ribbon、.hider-tabs、.hider-statusなどのクラスを参照して互換性を調整できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Hiderの設定で隠したい要素を有効にする。
2. 必要に応じてリボン、タブバー、ステータスバーの切り替えをホットキーに割り当てる。
3. テーマとの競合がある場合は、READMEのクラス対応表を参照してCSSを調整する。導入方法は添付READMEに記載されていない。

## 変更履歴

- 2026-12-23: 初回登録
