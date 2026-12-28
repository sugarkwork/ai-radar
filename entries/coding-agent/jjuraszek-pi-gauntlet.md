---
name: "pi-gauntlet"
genre: "coding-agent"
url: "https://github.com/jjuraszek/pi-gauntlet"
repo: "jjuraszek/pi-gauntlet"
license: "unknown"
stars: 25
language: "JavaScript"
created: "2026-05-28"
updated: "2026-12-22"
forks: 3
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 72324
archived: false
flags: ["unverified"]
risk_notes: "README添付本文は途中で切れており、各段階の詳細設定や実行条件の全容は確認できない。READMEの機能・効果の説明は作者による記述で、独立した動作検証ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130558279302496634"]
fetched_at: "2026-12-28T21:27:52.384167+00:00"
---

# pi-gauntlet

## 出来ること

- pi coding agent向けに、brainstorm → plan → implement → verify → ship のゲート式ワークフローを提供する。READMEによると、段階間に自動チェックを設け、複数モデルによる仕様批評、敵対的コードレビュー、完成した差分と文書を元の依頼文に照らす適合性チェックを行う。これらの効果はREADMEでの作者説明であり、独立検証はされていない。

## 目的・背景

- 作者は、長いタスクをエージェントに任せると元の依頼から逸れたり、レビューしにくい差分が大きくなったりする問題に対し、仕様から出荷までを段階化し、元の依頼文に対する確認を組み込む仕組みとして説明している。

## 依存関係

- READMEでは唯一の必須依存として pi-cohort を挙げている。pi-condense は必須ではないが、長い実行でツール出力を整理する用途として紹介されている。

## 実行条件

- pi coding agent用の独立した拡張として説明されている。導入に必要な環境・バージョン等の詳細は、添付README本文で確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の入口は、pi上で `/skill:gauntlet` を実行して変更内容を伝える方法。明示的な文章でブレインストーミングまたはgauntletの実行を依頼する場合も同意として扱う条件が説明されている。通常の実装依頼やエージェントからの提案だけでは開始同意にならない。次にブレインストーミングで仕様を作り、利用者が仕様を確認・承認するゲートがある。

## 変更履歴

- 2026-12-28: 初回登録
