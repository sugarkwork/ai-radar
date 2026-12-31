---
name: "PartPacker"
genre: "3d-motion"
url: "https://github.com/NVlabs/PartPacker"
repo: "NVlabs/PartPacker"
license: "unknown"
stars: 833
language: "Python"
created: "2025-05-14"
updated: "2025-06-26"
forks: 72
open_issues: 12
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 6405
archived: false
flags: ["unverified"]
risk_notes: "READMEはライセンスを示していないため、コードおよび生成物の利用条件は不明。推論には約10GBのGPUメモリ（float16想定）が必要とREADMEに記載されているが、実機での動作・性能は独立検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138274407936041149"]
fetched_at: "2026-12-31T18:05:58.908977+00:00"
---

# PartPacker

## 出来ること

- 単一視点画像からパーツ単位の3Dオブジェクトを生成する公式実装。READMEには画像入力による3D生成、メッシュのVAE再構成、GLBメッシュを2つのメッシュに分けるデータ処理が記載されている。

## 目的・背景

- 論文「PartPacker: Efficient Part-level 3D Object Generation via Dual Volume Packing」の公式実装として公開されている。

## 依存関係

- PyTorchとCUDAが必要。READMEで検証済みとされる環境はTorch 2.5.1 + CUDA 12.1。Windows手順にはPython 3.10、CUDA 12.4、Torch 2.5.1、TorchVision 0.20.1が記載されている。依存パッケージはrequirements.txtから導入する。

## 実行条件

- READMEによると、float16想定の推論でGPUメモリ約10GBを使用する。WindowsではNVIDIA 3090および4090で動作確認したと記載されている。複数GPUモードも用意されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsではPython 3.10とCUDA 12.4を導入し、リポジトリをcloneして仮想環境を作成する。Torch 2.5.1、TorchVision 0.20.1とrequirements.txtを導入し、`py app.py`を実行するとGradioアプリが起動する。READMEにはモデルを自動ダウンロードするとある。

## 変更履歴

- 2026-12-31: 初回登録
