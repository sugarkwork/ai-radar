---
name: "Grog3D"
genre: "3d-motion"
url: "https://huggingface.co/facebook/grog3d"
model: "facebook/grog3d"
license: "fair-noncommercial-research-license"
downloads: 1467
likes: 580
created: "2026-11-26"
updated: "2026-12-11"
flags: []
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2133147624618525123"]
fetched_at: "2026-12-26T03:19:49Z"
---

# Grog3D

## 出来ること

- 1枚以上の未姿勢推定RGB画像、または動画フレームからシーンメッシュを生成する。出力はPLY。オプションの`--texture`ではbase colour・metallic・roughnessを含むPBRテクスチャを生成し、GLBとして出力できる。公式モデルカードによると、VGGT-Ωが入力画像から点群とカメラを推定し、その点群で条件付けたTRELLIS.2ベースのボクセル生成器が形状を生成する。

## 目的・背景

- 疎な視点画像から、点群に基づいて観測部分を形状に反映し、未観測領域も生成する研究モデル。モデルカードは合成データのみで学習し、SCRREAM、ScanNet++、Tanks & Templesの疎視点再構成で比較手法中最高のF1を達成したと報告している。これは作者側の報告であり、独立測定ではない。未観測領域は再構成ではなく生成され、実シーンと一致しない場合がある。VGGT-Ωの点・カメラ推定誤差はメッシュに引き継がれ、メッシュの単位はメートルではない。

## 収録ファイル

- Hugging Face配布ページにはGrog3Dの構造・形状・テクスチャ用フローモデル重み（`ss_flow.pt`、`geo_flow.pt`、`tex_flow.pt`）と、推論に使うTRELLIS/TRELLIS.2デコーダ、VGGT-Ω、DINOv3のコンポーネントが掲載されている。Grog3D重みはFAIR Noncommercial Research License。TRELLIS/TRELLIS.2デコーダはMIT、VGGT-ΩはFAIR Noncommercial Research License、DINOv3はDINOv3 Licenseで、各条件の確認が必要。

## 実行条件

- 公式READMEに記載されたローカルCLIの条件はLinux x86_64、conda、NVIDIA GPUメモリ48GB以上。conda環境はCUDA 12.8 toolkitを導入し、Python 3.11とPyTorch 2.8.0を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順は、`git clone https://github.com/facebookresearch/grog3d.git`、`conda env create -f environment.yml`、`conda activate grog3d`、`bash install.sh`で環境を構築し、`hf download facebook/grog3d --local-dir ~/.cache/grog3d`で重みを配置する。推論例は`grog3d view0.png view1.png --out out/`。PBRテクスチャ付きGLBの例は`grog3d view0.png view1.png --out out/ --texture --bake-kernels trellis2-cuda`。README掲載の手順であり、実機での動作は確認していない。

## 変更履歴

- 2026-12-26: 初回登録
