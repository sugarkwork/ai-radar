---
name: "OpenDM / DM1-Flash"
genre: "3d-motion"
url: "https://github.com/dexmal/opendm"
repo: "dexmal/opendm"
license: "Apache-2.0"
stars: 2663
language: "Python"
created: "2026-07-06"
updated: "2026-12-31"
forks: 169
open_issues: 4
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 23
size_kb: 26510
archived: false
flags: ["unverified"]
risk_notes: "README本文は途中までの提供で、依存関係・実行条件・最短手順の記載を確認できない。元投稿の178作業比較（54.87%対62.92%）は提供されたREADME部分では確認できず、ここでは採用していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/rS_alonewolf/status/2137945488758554800"]
fetched_at: "2026-12-31T11:37:36.817327+00:00"
---

# OpenDM / DM1-Flash

## 出来ること

- 公式READMEでは、DM1-Flashを推論と器用なロボット操作を統合した5Bパラメータのロボット基盤モデルとして説明している。Thinkingモードは明示的な推論、Non-Thinkingモードは低遅延の動作生成に対応すると記載。ベンチマーク結果も掲載されているが、README上の著者報告であり、独立検証ではない。

## 目的・背景

- READMEによると、ロボットの実演データと各動作の理由を組み合わせて「何をするか」と「どう動くか」を学習し、視覚フィードバックによるエラー修正を目指す。

## 依存関係

- READMEで確認できる範囲に具体的な依存関係の記載なし。

## 実行条件

- READMEで確認できる範囲にローカル実行のハードウェア・ソフトウェア要件の記載なし。READMEはvLLM-Omniでの単一GPU対応を告知しているが、必要なGPU仕様はこの資料から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはHugging FaceのDM1-FlashモデルページとvLLM-Omniデプロイガイドを案内している。具体的なインストールや実行コマンドは、提供されたREADME部分では確認できない。

## 変更履歴

- 2026-12-31: 初回登録
