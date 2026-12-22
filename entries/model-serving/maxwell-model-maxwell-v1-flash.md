---
name: "Maxwell-V1-Flash"
genre: "model-serving"
url: "https://github.com/maxwell-model/Maxwell-V1-Flash"
flags: ["unverified"]
risk_notes: "性能値は作者による内部評価。6.7倍は256K・同一形状条件のカーネル比較であり、推論全体の速度向上を示す値ではない。投稿の全面的な優位性は確認できない。"
repo: "maxwell-model/Maxwell-V1-Flash"
stars: 48
forks: 6
open_issues: 0
size_kb: 1666
language: "unknown"
created: "2026-09-28"
updated: "2026-11-25"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2122566874206752949"]
fetched_at: "2026-12-22T14:28:26.848769+00:00"
---

# Maxwell-V1-Flash

## 出来ること

- 35B総パラメータ、トークン当たり3B活性のMoE言語モデル。作者によると最大256Kトークンの文脈を扱う。

## 目的・背景

- ブロック疎注意で遠隔ブロックを選択し、長文推論時の注意計算を抑える設計。45層のうち最初の3層は密な層、残り42層はMoE層。

## 依存関係

- 提示されたREADME範囲では依存パッケージを確認できない。

## 実行条件

- 公式モデル配布先は https://huggingface.co/maxwell-model/Maxwell-V1-Flash 。必要なGPUメモリや実行環境の詳細は提示範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのModel Linksから公式Hugging Face配布先を参照する。提示範囲には推論コマンドの記載がない。

## 変更履歴

- 2026-12-22: 初回登録
