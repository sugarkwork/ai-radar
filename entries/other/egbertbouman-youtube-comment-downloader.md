---
name: "youtube-comment-downloader"
genre: "other"
url: "https://github.com/egbertbouman/youtube-comment-downloader"
repo: "egbertbouman/youtube-comment-downloader"
stars: 1295
forks: 268
open_issues: 1
size_kb: 49
language: "Python"
created: "2015-08-31"
updated: "2026-10-15"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135512205659402247"]
fetched_at: "2026-12-23T12:11:32.821850+00:00"
---

# youtube-comment-downloader

## 出来ること

- READMEによると、YouTube Data APIを使わず動画のコメントを取得できる。CLIではJSONL、JSON、CSV、セミコロン区切りCSVを指定でき、件数制限や人気順・新着順の選択がある。Pythonからも利用できる。

## 目的・背景

- 動画への質問や感想を収集し、視聴者の関心を調べる際の入力データ作成に使える。READMEはコメント取得を説明しており、分析や投稿の自動化は説明していない。

## 依存関係

- Pythonパッケージとしてpipで導入する。個別の依存パッケージは添付READMEに記載がない。

## 実行条件

- READMEはPython仮想環境を推奨している。Pythonの対応バージョンやOSは添付READMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install youtube-comment-downloader` で導入する。
2. `youtube-comment-downloader --url https://www.youtube.com/watch?v=ScMzIvxBSi4` を実行する。READMEの例では `ScMzIvxBSi4.jsonl` に保存される。
3. CSVが必要なら `youtube-comment-downloader --youtubeid ScMzIvxBSi4 --output comments.csv --format csv` を使う。

## 変更履歴

- 2026-12-23: 初回登録
