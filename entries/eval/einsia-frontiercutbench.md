---
name: "FrontierCutBench"
genre: "eval"
url: "https://github.com/Einsia/FrontierCutBench"
repo: "Einsia/FrontierCutBench"
flags: ["unverified"]
risk_notes: "READMEでは評価用コード一式を公開し、タスクパッケージと素材はHugging Faceで配布すると説明している。評価用の正解参照データはテスト汚染防止のため非公開。実行手順、実行条件、依存関係は確認できず、実用性と再現性は未確認。投稿の「13エージェント」の順位・スコアはREADMEにも掲載されているが、ここでは公開者の報告として記載。"
stars: 14
forks: 0
open_issues: 3
size_kb: 402
language: "Python"
created: "2026-12-17"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/EinsiaAI/status/2134295186049990940"]
fetched_at: "2026-12-21T19:01:54.671765+00:00"
---

# FrontierCutBench

## 出来ること

- READMEによると、動画編集・生成を行う自律エージェントを、実写素材を使う225タスク・9カテゴリ・3段階の決定性で評価するベンチマーク。評価用コード一式、コンテナのベース仕様、タスクメタデータ索引、順位表、文書を含む。タスクパッケージと素材はHugging Faceで配布される。

## 目的・背景

- 公開者は、実際の動画制作では素材理解、編集計画、コードまたは編集ツールの操作、完成動画のレンダリングまで一連の作業が必要としている。README掲載の順位表では13エージェントを225タスクで評価し、Manus 2.0の総合スコアを56.82としている。これらの評価結果はREADMEでの公開者の報告であり、独立検証結果ではない。

## 依存関係

- READMEから具体的なソフトウェア依存関係は確認できない。

## 実行条件

- READMEから必要なOS、ハードウェア、ランタイム、アカウント等の実行条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEには具体的な導入・実行コマンドが記載されていない。説明上、評価用コードは本リポジトリ、タスクパッケージと素材はHugging Faceにある。評価用の正解参照データは公開アーカイブから除外されている。

## 変更履歴

- 2026-12-22: 初回登録
