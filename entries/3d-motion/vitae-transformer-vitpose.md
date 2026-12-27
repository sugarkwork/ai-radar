---
name: "ViTPose / ViTPose++"
genre: "3d-motion"
url: "https://github.com/ViTAE-Transformer/ViTPose"
repo: "ViTAE-Transformer/ViTPose"
license: "Apache-2.0"
stars: 2241
language: "Python"
created: "2022-04-27"
updated: "2025-12-25"
forks: 280
open_issues: 110
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 11014
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載されたAPは著者による評価結果で、ここで独立に再現・検証していない。READMEはCOCO人物検出器の結果（person mAP 56）を前提としている。投稿文の「各関節のheatmapで最大応答位置を読む」という説明は、提示されたREADME本文からは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2137216938438987916"]
fetched_at: "2026-12-27T16:03:23.252430+00:00"
---

# ViTPose / ViTPose++

## 出来ること

- 画像内の人物の身体キーポイントを推定するViTPoseおよびViTPose++のPyTorch実装。READMEでは単一タスクおよび複数データセットで学習したモデルの評価設定と結果を掲載している。

## 目的・背景

- ViTPoseは人間の姿勢推定向けのVision Transformerベースラインとして紹介され、ViTPose++は汎用的な身体姿勢推定向けの拡張として案内されている。README記載のCOCO評価では人物検出結果を入力に利用する。

## 依存関係

- README本文にある依存関係の記載だけでは、必要なパッケージやバージョンを特定できない。

## 実行条件

- READMEはPyTorch実装と説明し、画像・動画のHugging Face Spacesデモを案内している。ローカル実行に必要なOS、Python/PyTorch版、ハードウェア条件は提示されたREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのUsage節を参照して利用する。提示されたREADME本文にはUsage節の具体的な手順が含まれていないため、ここでは実行コマンドを特定できない。

## 変更履歴

- 2026-12-27: 初回登録
