---
name: "TotalSegmentator"
genre: "other"
url: "https://github.com/wasserth/TotalSegmentator"
repo: "wasserth/TotalSegmentator"
license: "Apache-2.0"
stars: 3202
language: "Python"
created: "2022-01-19"
updated: "2026-11-25"
forks: 515
open_issues: 94
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 30
size_kb: 38406
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/thegreatest_sv/status/2120219688974110859"]
fetched_at: "2026-11-30T05:41:28.591618+00:00"
---

# TotalSegmentator

## 出来ること

- CT画像またはMR画像から解剖学的構造をセグメンテーションする。READMEでは、標準タスク `total` は117クラス、`total_mr` はMR画像の50クラスと説明されている。

## 目的・背景

- READMEによると、異なるスキャナー、施設、撮像プロトコルのCT・MR画像を用いて学習したツール。医療機器ではなく、臨床用途を意図していないと明記されている。出典: https://github.com/wasserth/TotalSegmentator

## 依存関係

- Python 3.10以上、PyTorch 2.0.0以上。`--preview` を使う場合はFURYが必要で、FURY 2未満ではxvfbも必要。

## 実行条件

- READMEではUbuntu、Mac、Windows、およびCPU・GPUで動作すると記載。CPUでは `--fast` または `--roi_subset`、MシリーズMacでは `--device mps` を使う方法が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install TotalSegmentator` で導入後、CTは `TotalSegmentator -i ct.nii.gz -o segmentations`、MRは `TotalSegmentator -i mri.nii.gz -o segmentations --task total_mr` で実行する。入力はNIfTIファイル、または患者1人分のDICOMスライスを含むフォルダーかZIPファイル。

## 変更履歴

- 2026-12-04: 初回登録
