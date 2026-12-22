---
name: "MIDI-3D"
genre: "3d-motion"
url: "https://github.com/VAST-AI-Research/MIDI-3D"
flags: ["unverified"]
risk_notes: "品質・空間関係の精度・汎化性能は作者の説明。実用性・再現性は未確認。約30GBのVRAMはテクスチャ生成時の目安として記載されている。"
repo: "VAST-AI-Research/MIDI-3D"
stars: 982
forks: 77
open_issues: 16
size_kb: 24116
language: "Python"
created: "2025-03-03"
updated: "2026-11-28"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Maxdkhye/status/2134527052523147515"]
fetched_at: "2026-12-21T08:42:20.551188+00:00"
---

# MIDI-3D

## 出来ること

- 作者によると、単一画像の分割マップを利用し、複数の3D物体を同時生成する。物体間の空間関係を考慮し、推論スクリプトはGLBシーンを出力する。テクスチャ付き生成も提供される。実用性・再現性は未確認。

## 目的・背景

- CVPR 2025の研究に基づき、事前学習済み画像から3Dへの物体生成モデルを多实例拡散モデルに拡張する。ゲーム用素材制作では、生成シーンをBlenderなどで調整する用途が考えられる。ゲーム用の衝突判定や操作機能の生成はREADMEに記載されていない。

## 依存関係

- PyTorch、torchvision、requirements.txtの依存パッケージを導入する。分割にはGrounded SAMの実行スクリプトを提供。テクスチャ生成にはMV-Adapter、評価にはPyTorch3Dを追加する。Gradioは4.44.1を指定。

## 実行条件

- READMEはtorch > 2と環境に合うCUDA版の選択を指定する。Conda環境の例はPython 3.10。テクスチャ生成には約30GBのVRAMが必要になる場合がある。推論スクリプトはモデル重みを自動取得する。対応OSの明示はREADMEにない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneして移動し、必要に応じてPython 3.10のConda環境を作る。CUDAに合うtorchとtorchvisionを導入し、pip install -r requirements.txtを実行する。デモは python gradio_demo.py で起動する。CLIでは python -m scripts.grounding_sam --image assets/example_data/Cartoon-Style/04_rgb.png --labels lamp sofa table dog --output ./ で分割マップを作成する。付属の別の画像・分割マップを使う推論例は python -m scripts.inference_midi --rgb assets/example_data/Cartoon-Style/00_rgb.png --seg assets/example_data/Cartoon-Style/00_seg.png --output-dir "./" 。output.glbが保存されるとREADMEに記載。

## 変更履歴

- 2026-12-22: 初回登録
