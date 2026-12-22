---
name: "BPT — Scaling Mesh Generation via Compressive Tokenization"
genre: "3d-motion"
url: "https://github.com/Tencent-Hunyuan/bpt"
flags: ["unverified"]
risk_notes: "READMEのclone先はwhaohan/bptで、対象URLと異なる。ライセンス条件は添付READMEでは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "Tencent-Hunyuan/bpt"
stars: 314
forks: 16
open_issues: 5
size_kb: 39830
language: "Python"
created: "2024-11-11"
updated: "2025-07-30"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134499038963917197"]
fetched_at: "2026-12-21T10:02:14.608393+00:00"
---

# BPT — Scaling Mesh Generation via Compressive Tokenization

## 出来ること

- BPTはブロック単位の座標索引と三角形のパッチ集約でメッシュをトークン化する。著者は元の系列比約75%の短縮と8千面超の生成を報告。公開計画では点群条件付き推論、チェックポイント、評価指標が提供済みで、画像条件付き推論と学習は未提供。

## 目的・背景

- 三角形メッシュの座標表現に生じる系列の重複を減らし、生成時により多くの面を扱うことを目指す研究。論文は arXiv:2411.07025。

## 依存関係

- README指定はPython 3.9、PyTorch 2.1.2、torchvision 0.16.2、CUDA 12.1、requirements.txt。重み取得にはhuggingface_hub[cli]を使用。

## 実行条件

- Linux向け手順。著者によればfp16で約12GBのVRAM、メッシュ1件あたり平均約2分。公開重みは点エンコーダーを微調整したlite版。Windows対応は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのclone先と対象リポジトリの相違を確認したうえで対象を取得する。READMEに従いcondaでPython 3.9環境を作り、指定のCUDA版PyTorchとrequirements.txtを導入する。Hugging FaceのCLIでwhaohan/bptの重みをweightsへ取得。main.pyにconfig/BPT-open-8k-8-16.yaml、チェックポイント、出力先、--batch_size 1、--temperature 0.5、--input_type mesh、入力メッシュディレクトリを指定する。評価はmetrics.pyに入力・出力ディレクトリを指定。

## 変更履歴

- 2026-12-22: 初回登録
