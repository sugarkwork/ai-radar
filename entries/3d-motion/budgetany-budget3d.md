---
name: "Budget3D"
genre: "3d-motion"
url: "https://github.com/BudgetAny/Budget3D"
repo: "BudgetAny/Budget3D"
license: "unknown"
stars: 105
language: "Python"
created: "2026-11-11"
updated: "2026-12-24"
forks: 13
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 16
size_kb: 1081
archived: false
flags: ["unverified"]
risk_notes: "READMEは本実装を非公式のオープンソース実装と説明し、独立した実機検証や再現性は確認できていない。実行にはCUDA GPUが必要。コードはMIT、重みはApache-2.0と記載されるが、必要なDINOv3とFLUX.2 VAEは別ライセンスで配布外。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2129878592217903420"]
fetched_at: "2027-01-02T12:01:17.532445+00:00"
---

# Budget3D

## 出来ること

- 単一画像から3D Gaussian splats（PLY）を生成する。READMEによると、IdolとIdol-turboを微調整したチェックポイントで、入力画像・ノイズ・カメラを保ったままトークン予算を変えられる。潜在表現の変化が小さい領域は粗いトークンにまとめ、変化の大きい領域には高解像度トークンを割り当てる設計。

## 目的・背景

- BudgetPixのcompute-adaptive tokenization手法を画像から3D生成へ拡張した、BudgetAnyによる非公式実装。

## 依存関係

- READMEの導入手順ではIdol SDKのコードと依存関係、DINOv3画像エンコーダー、Idol由来の重み、FLUX.2 VAEを利用する。DINOv3とFLUX.2 VAEはリリースに含まれず、それぞれ独自のライセンスがあると記載。

## 実行条件

- Python 3.11〜3.13（READMEでテスト済みとするのは3.12）とCUDA GPU。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、Budget3DとIdol SDKを取得し、指定コミット956439fをチェックアウトしてrequirements.txtをインストールする。DINOv3エンコーダーを一度変換し、Hugging FaceからBudget3Dの重みを取得後、`python scripts/sample.py --ckpt weights/budget3d_idol.safetensors --image photo.jpg --budget 0.5 --out photo.ply` を実行する。Idol-turboでは`--turbo`とTurbo用チェックポイントを指定する。

## 変更履歴

- 2027-01-02: 初回登録
