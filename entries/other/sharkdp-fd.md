---
name: "fd"
genre: "other"
url: "https://github.com/sharkdp/fd"
flags: ["unverified"]
risk_notes: "元投稿の「サイズで絞る」という説明は、確認できたREADMEの記載では裏付けられないため掲載しない。"
repo: "sharkdp/fd"
stars: 45539
forks: 1336
open_issues: 196
size_kb: 2697
language: "Rust"
created: "2017-05-09"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 36
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135399966239604831"]
fetched_at: "2026-12-22T20:40:17.476672+00:00"
---

# fd

## 出来ること

- ファイルシステム内の項目を検索するコマンドラインツール。正規表現またはglobによる検索、拡張子指定、隠しファイルやignore対象の検索ができる。

## 目的・背景

- READMEでは、fdをfindの機能すべてを置き換えるものではなく、多くの用途に向けた簡潔で高速、使いやすい代替として説明している。

## 依存関係

- 確認できたREADMEの範囲では不明。

## 実行条件

- コマンドラインから実行する。OS別の対応条件は確認できたREADMEの範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `fd -e md` でカレントディレクトリ以下のMarkdownファイルを検索。特定のディレクトリを対象にする場合は `fd passwd /etc` のように検索語の後にパスを指定する。隠しファイルも含める場合は `-H`、ignore対象も含める場合は `-I` を付ける。

## 変更履歴

- 2026-12-22: 初回登録
