---
name: "trellis2-cuda"
genre: "3d-motion"
url: "https://github.com/suvadityamuk/trellis2-cuda"
repo: "suvadityamuk/trellis2-cuda"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "9.1倍などのベンチマーク値は作者がREADMEで報告したもので、独立検証は未確認。H200で5枚を処理し、モデル読み込みを除外した計測と記載されている。利用環境での再現性・実用性は未確認。"
stars: 56
forks: 5
open_issues: 1
size_kb: 7526
language: "Cuda"
created: "2026-10-07"
updated: "2026-12-01"
archived: false
commits_30d: 1
commits_90d: 23
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132822988668252162"]
fetched_at: "2026-12-26T08:50:19.639147+00:00"
---

# trellis2-cuda

## 出来ること

- 画像1枚から、リメッシュ・簡略化・UV展開・PBRテクスチャ焼き込みを行ったGLBを生成するCUDA C++実装。READMEには4096²テクスチャ、最大100万面の設定で公式example.pyと同じ出力設定を使うとある。通常の高速ビルドと、公式PyTorchパイプラインに対するbitwise一致をうたうparityビルドを選べる。

## 目的・背景

- READMEによると、公式パイプラインでは画像からGLBを作る処理のうち、リメッシュ・簡略化・UV展開・テクスチャ焼き込みなどのto_glb工程に時間がかかるため、画像エンコーダーからGLB出力までをC++/CUDAで実装している。作者のH200・画像5枚の計測では、高速ビルドは公式PyTorch eagerの合計558.4秒に対して61.4秒。これはREADMEに記載された作者の測定値で、独立検証済みの結果ではない。

## 依存関係

- README記載: CUDA拡張を含むC++/CUDA実装で、第三者コードとしてflash-attention、CuMesh、cuBVH、xatlas、FlexGEMM、nvdiffrast、cudnn-frontend、cutlass、libwebpなどを利用。推論スクリプトの準備にはhuggingface_hubとPillowが必要で、背景が透過していない画像を受け付ける場合はrembgとonnxruntimeも必要。チェックポイントは約16GBと記載されている。

## 実行条件

- README記載: Linux x86_64、NVIDIA H200/H100（sm_90）またはRTX PRO 6000/RTX 50シリーズ（sm_120）、CUDA 12.4以上（sm_120は12.8）、nvcc、cuDNN 9、CMake 3.24以上、Ninja、Git、Python 3。DINOv3画像エンコーダーの利用にはHugging Face上でライセンス受諾が必要。初回にGPU向けビルドとチェックポイントの取得を行う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例: `git clone https://github.com/suvadityamuk/trellis2-cuda && cd trellis2-cuda`、`pip install huggingface_hub pillow`、`hf auth login`（またはHF_TOKEN設定）、続けて `python scripts/infer.py image.png -o out.glb`。背景透過画像でない場合の背景除去にはrembgとonnxruntimeも導入する。初回実行時にビルドとチェックポイント取得が行われる。

## 変更履歴

- 2026-12-26: 初回登録
