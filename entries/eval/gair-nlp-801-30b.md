---
name: "801-30B — No Second Run: Does RSI Stop at Frontier Pre-training?"
genre: "eval"
url: "https://github.com/GAIR-NLP/801-30B"
repo: "GAIR-NLP/801-30B"
license: "Apache-2.0"
stars: 101
language: "unknown"
created: "2026-11-01"
updated: "2026-11-04"
forks: 9
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 17
size_kb: 45417
archived: false
flags: ["unverified"]
risk_notes: "READMEでは801-30B-A3B-Baseは「coming soon」。モデル本体の入手可否や、README記載の手法・結果の独立再現性は確認できない。性能値・改善幅はプロジェクト側の報告。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122511299728859629"]
fetched_at: "2026-12-22T12:34:05.036550+00:00"
---

# 801-30B — No Second Run: Does RSI Stop at Frontier Pre-training?

## 出来ること

- 公式READMEは、事前学習全体を一度しか実行できない状況でRSIを成立させるため、再実行可能な小さなループに分ける設計を説明している。内容は、インフラ・データのデバッグ、Tiny-SFTなどによるチェックポイントの事後学習ポテンシャル評価、経験的判断を指標化する分類器開発・サイト発見・クロール網羅性の改善。READMEは技術報告と軽量SFTデータセットへのリンクも案内している。

## 目的・背景

- READMEの説明では、フロンティア事前学習は試行コストが非常に高く、単一のスコアから事後学習後の伸びしろを判断しにくいため、事前学習全体の単純な「提案→実行→測定→更新」ループを閉じられない。そこで、小さく再実行できるデバッグループ、事後学習ポテンシャルを見るレシピループ、判断を定量化する経験から指標へのループを構成する。

## 依存関係

- READMEに実行用ソフトウェアの依存関係は記載されていない。

## 実行条件

- READMEはモデルを「coming soon」としており、モデル本体の利用条件や実行環境は示していない。技術報告に記された大規模学習の実行環境の詳細は、このREADMEだけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEから確認できるのは手法の概要であり、再現可能な実行コマンドや具体的な設定手順は掲載されていない。評価設計を調べる場合は、READMEが案内する技術報告と軽量SFTデータセットを参照する。

## 変更履歴

- 2026-12-22: 初回登録
