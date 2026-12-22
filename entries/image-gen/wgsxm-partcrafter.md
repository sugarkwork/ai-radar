---
name: "PartCrafter"
genre: "image-gen"
url: "https://github.com/wgsxm/PartCrafter"
repo: "wgsxm/PartCrafter"
license: "MIT"
stars: 2564
language: "Python"
created: "2025-06-09"
updated: "2026-04-16"
forks: 175
open_issues: 8
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 43852
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135104771040194760"]
fetched_at: "2026-12-21T23:48:15.607238+00:00"
---

# PartCrafter

## 出来ること

- 公式READMEは、単一のRGB画像から複数のパーツやオブジェクトを一度に生成する構造化3D生成モデルと説明しています。オブジェクト単位の生成、画像からの3Dシーン生成、パーツ数のVLM提案、実写画像向けのスタイル変換の手順も掲載されています。これらはREADMEに記載された機能説明であり、独立した実機検証結果ではありません。

## 目的・背景

- READMEによると、PartCrafterはObjaverseのレンダリング画像で学習されており、実写画像を使う際にはドメイン差を埋める方法としてスタイル変換を案内しています。

## 依存関係

- READMEのインストール例はPython 3.11とPyTorch 2.5.1、torchvision 0.20.1、torchaudio 2.5.1（CUDA 12.4向け）を使い、追加依存関係を `bash settings/setup.sh` で導入します。root権限がなくconda環境を使う場合のグラフィックスライブラリ導入例として、libegl、libglu、pyopenglも挙げています。

## 実行条件

- READMEはCUDA対応GPUとVRAM 8GB以上を要件として挙げています。インストールはDebian 12とNVIDIA H20 GPUでテストしたとの記述があります。Windowsについては公式READMEがPRとforkの手順を案内していますが、この登録では公式リポジトリのWindowsでの動作確認済みとは扱いません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例では、Python 3.11のconda環境を作成し、CUDA 12.4向けPyTorchをインストールした後、公式リポジトリをcloneして `bash settings/setup.sh` を実行します。続いて `python scripts/inference_partcrafter.py --image_path assets/images/np3_2f6ab901c5a84ed6bbdf85a67b22a2ee.png --num_parts 3 --tag robot --render` を実行するとする手順が記載されています。必要なPartCrafterとRMBGの重みは自動ダウンロードされ、結果は `./results/robot` に保存されるとの説明です。

## 変更履歴

- 2026-12-22: 初回登録
