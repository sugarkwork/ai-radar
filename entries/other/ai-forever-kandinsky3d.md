---
name: "Kandinsky3D"
genre: "other"
url: "https://github.com/ai-forever/Kandinsky3D"
repo: "ai-forever/Kandinsky3D"
license: "Apache-2.0"
stars: 218
language: "Python"
created: "2026-12-29"
updated: "2026-12-30"
forks: 13
open_issues: 8
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 9025
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能値・比較結果は作者による内部データセットでの評価で、独立検証ではありません。記載されたH100ベンチマークはデスクトップGPUの必要VRAMを保証しません。geometryモデルが利用するDINOv3 ViT-H+はアクセス制限付きリポジトリで、初回利用前にアクセス申請とHugging Face認証が必要です。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138440011460562989"]
fetched_at: "2026-12-31T03:37:45.822192+00:00"
---

# Kandinsky3D

## 出来ること

- 画像から三角形メッシュを生成し、albedo mapとmetallic-roughness mapを作成して、テクスチャ付きGLBとして出力する。READMEでは、geometry生成を粗いメッシュの生成と表面詳細の追加の2段階で説明している。

## 目的・背景

- README記載の処理では、画像特徴から固定格子上の潜在表現を予測して粗いメッシュを生成し、その表面点と同じ画像の高解像度特徴を使って詳細を復元する。

## 依存関係

- READMEのPython venv手順はPython 3.12、PyTorch 2.7.1、torchvision 0.22.1、CUDA 12.8の例を示し、requirements.txtのインストールと拡張機能のビルドを案内している。Conda手順ではLinux x86_64/WSL2向けにCUDA toolkitとC++コンパイラを導入する。

## 実行条件

- READMEはcompute capability 8.0以上のNVIDIA GPUと互換ドライバーを要求している。Python venv手順ではCUDA toolkitとC++コンパイラも必要。geometryモデルはDINOv3 ViT-H+を読み込むため、初回実行前に対象Hugging Faceリポジトリへのアクセス申請と認証が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのLinux x86_64/WSL2向けConda手順では、リポジトリのルートで `bash install.sh` を実行し、続けて `conda activate kandinsky3d`。推論コマンドの詳細は、提供されたREADME本文では確認できない。

## 変更履歴

- 2026-12-31: 初回登録
