---
name: "SketchIn-between"
genre: "video-gen"
url: "https://github.com/YinHan-Zhang/SketchIn-between"
repo: "YinHan-Zhang/SketchIn-between"
license: "Apache-2.0"
stars: 9
language: "Python"
created: "2026-12-28"
updated: "2026-12-29"
forks: 0
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 65998
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Machinedelusion/status/2138683350646997121"]
fetched_at: "2026-12-31T19:38:42.182029+00:00"
---

# SketchIn-between

## 出来ること

- 最初と最後の線画から46フレームの線画シーケンスを生成し、中間キーフレームを追加して動きを誘導できます。DenseまたはMotion Sparse Attentionを選択できます。README記載の仕様であり、独立した実機検証結果ではありません。

## 目的・背景

- 端点の動きの対応関係を予測し、予測軌跡に沿って端点特徴を運び、軌跡誘導型attentionで中間フレームを生成する構成です。

## 依存関係

- READMEではPyTorch 2.8.0、torchvision 0.23.0、requirements.txt記載の依存関係、flash-attn 2.8.3を案内しています。推論にはWan-Move-14B-480Pのベースモデル、SketchInbetweenのアダプターと軌跡予測器、DINOv2のソースと重み、SuperGluePretrainedNetworkのソースと重みが必要です。

## 実行条件

- README記載の条件はLinux、Python 3.10、CUDA 12.8、BF16対応NVIDIA GPUです。入力は832×480のRGBまたはグレースケールPNG/JPEG。推論結果として46枚のPNG、12 FPSのMP4プレビュー、run.jsonを出力すると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、依存関係と必要なモデル資産を用意してから `python gradio.py` でローカルGradioアプリを起動します。CLIでは `python infer.py --check` にベースモデル、重み、DINOv2、端点画像のパスを指定して確認し、続けて `python infer.py` に同じパスと `--output` を指定して実行します。中間観測は `--keyframe INDEX=PATH` で追加できます。

## 変更履歴

- 2026-12-31: 初回登録
