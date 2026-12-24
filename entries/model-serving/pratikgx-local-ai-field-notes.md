---
name: "Local AI field notes"
genre: "model-serving"
url: "https://github.com/pratikgx/local-ai-field-notes"
repo: "pratikgx/local-ai-field-notes"
license: "unknown"
stars: 27
language: "Python"
created: "2026-10-10"
updated: "2026-12-23"
forks: 1
open_issues: 1
commits_30d: 39
commit_cadence: "daily"
commits_90d: 87
size_kb: 26326
archived: false
flags: ["unverified"]
risk_notes: "投稿文のGemma 4 E2B、LiteRTのApple Core AI/Metal比較値は、添付READMEでは確認できないため、リポジトリの検証結果としては扱わない。README記載のベンチマーク手順も独立実測ではない。ライセンスはGitHub測定値でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135889221185601879"]
fetched_at: "2026-12-24T04:07:42.201310+00:00"
---

# Local AI field notes

## 出来ること

- ローカルAIに関する学習記録、試した内容や問題の記録、実行したモデルのメモリ使用量・速度を掲載。Macでベンチマークを再実行し、結果を記録する手順もREADMEにある。

## 目的・背景

- 作者は、自分のハードウェアでAIを動かす方法やローカルAIの構築者について、初心者向けに学習記録を共有すると説明している。

## 依存関係

- READMEのベンチマーク手順では、別環境にmlx-lmをインストールすると記載。その他の依存関係はREADMEから確認できない。

## 実行条件

- README記載の手順はMac向け。GPUを使う他の処理を一時停止してから `bash scripts/bench.sh` を実行し、結果は `results/` と `models.md` に記録される。作者の環境はApple M5 Pro搭載Mac mini、ユニファイドメモリ64 GB。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MacでGPUを使う他の処理を一時停止し、リポジトリ内で `bash scripts/bench.sh` を実行する。スクリプトは別環境にmlx-lmをインストールし、メモリに収まるモデルを選んで速度とメモリ使用量を記録するとREADMEにある。

## 変更履歴

- 2026-12-24: 初回登録
