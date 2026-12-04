---
name: "MedSAM"
genre: "other"
url: "https://github.com/bowang-lab/MedSAM"
repo: "bowang-lab/MedSAM"
license: "Apache-2.0"
stars: 4461
language: "Jupyter Notebook"
created: "2023-04-22"
updated: "2025-05-07"
forks: 608
open_issues: 20
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 63411
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/thegreatest_sv/status/2120219688974110859"]
fetched_at: "2026-11-30T05:41:42.334625+00:00"
---

# MedSAM

## 出来ること

- 医用画像内の対象をバウンディングボックスで指定し、セグメンテーションを実行する。コマンドライン、Jupyter Notebook、GUIの利用方法を案内している。

## 目的・背景

- 医用画像向けの「Segment Anything in Medical Images」。公式READMEはNature Communications掲載論文を引用している。

## 依存関係

- README記載の環境はPython 3.10、PyTorch 2.0。GUIの利用にはPyQt5が必要。学習用前処理ではconnected-components-3dも必要。

## 実行条件

- 推論には別途ダウンロードしたMedSAMモデルチェックポイントが必要。READMEの学習手順はデモデータセットとSAMチェックポイントを用い、複数GPUの場合は5台のA100ノード（合計20 GPU）で学習したと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従いPython 3.10のconda環境を作成し、PyTorch 2.0を導入してリポジトリ内で `pip install -e .` を実行する。MedSAMチェックポイントを配置し、`python MedSAM_Inference.py` でデモ画像を推論する。GUIはPyQt5導入後に `python gui.py` で起動する。

## 変更履歴

- 2026-12-04: 初回登録
