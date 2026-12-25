---
name: "DreamGaussian4D"
genre: "3d-motion"
url: "https://github.com/jiawei-ren/dreamgaussian4d"
flags: ["unverified"]
risk_notes: "投稿にある動的最適化約4.5分という所要時間は添付READMEでは確認できない。対応OSと必要GPUメモリ量の明記もない。"
repo: "jiawei-ren/dreamgaussian4d"
stars: 621
forks: 36
open_issues: 11
size_kb: 744196
language: "Python"
created: "2023-12-28"
updated: "2026-12-10"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133479816070627554"]
fetched_at: "2026-12-25T05:50:40.027799+00:00"
---

# DreamGaussian4D

## 出来ること

- 公式READMEでは、画像から駆動動画を生成し、静的3D生成と動的生成を行う手順を案内している。動画を入力するVideo-to-4Dにも対応する。時間方向の最適化後にOBJを出力し、Stop-motion-OBJアドオンでBlenderにメッシュ連番を読み込める。

## 目的・背景

- Gaussian Splattingを用い、時間とともに形状が変わる3D表現を生成する研究実装。静的3D生成にはLGMまたはDreamGaussianを使用する。

## 依存関係

- READMEの導入例はPython 3.10、CUDA 11.8、PyTorch 2.1.0、torchvision 0.16.0、torchaudio 2.1.0、xformers 0.0.23を使用する。requirements.txt、改変版diff-gaussian-rasterization、simple-knn、nvdiffrastも導入する。LGM利用時は事前学習済み重みを取得する。Blenderへの読み込みにはStop-motion-OBJアドオンを使用する。

## 実行条件

- READMEにCUDA環境の構築手順がある。省メモリ・高速化向けにconfigs/4d_low.yamlとconfigs/4d_demo.yamlが案内されている。gen_vid.pyの実行後に動画が黒くなる場合は、PyTorch 2.0以上か確認するよう記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのImage-to-4D手順に従い環境と依存関係を導入する。必要なら `python scripts/process.py data/anya.png` で画像を前処理する。`python scripts/gen_vid.py --path data/anya_rgba.png --seed 42 --bg white` で駆動動画を生成し、`python lgm/infer.py big --test_path data/anya_rgba.png` で静的3Dを生成する。`python main_4d.py --config configs/4d.yaml input=data/anya_rgba.png mesh_format=obj` で動的生成とOBJ出力を行う。BlenderではStop-motion-OBJを導入し、File → Import → Mesh Sequenceからlogsディレクトリのファイル名を指定してMaterial per Frameを有効にする。

## 変更履歴

- 2026-12-25: 初回登録
