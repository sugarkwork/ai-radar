---
name: "StreamDiffusion"
genre: "image-gen"
url: "https://github.com/cumulo-autumn/StreamDiffusion"
repo: "cumulo-autumn/StreamDiffusion"
license: "Apache-2.0"
stars: 10849
language: "Python"
created: "2023-11-28"
updated: "2024-12-04"
forks: 835
open_issues: 113
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 124580
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136540732563308940"]
fetched_at: "2026-12-25T23:41:23.692267+00:00"
---

# StreamDiffusion

## 出来ること

- 拡散モデルのパイプラインを使い、リアルタイムのテキストから画像・画像から画像生成を行うためのPythonライブラリ。READMEはStream Batch、Residual Classifier-Free Guidance、Stochastic Similarity Filter、IO Queues、KV-cacheの事前計算などを機能として挙げている。

## 目的・背景

- READMEによると、拡散モデルを使った画像生成をリアルタイムかつインタラクティブにするための、パイプラインレベルの仕組みとして説明されている。

## 依存関係

- READMEの利用例はPyTorch、Hugging Face Diffusers、StreamDiffusionを使用し、任意でTiny VAE、LCM LoRA、xformersによる設定例も示す。インストール手順ではPython 3.10、PyTorch 2.1.0、torchvision 0.16.0、xformersを案内し、CUDA 11.8または12.1のコマンド例を掲載。TensorRT拡張のインストール手順もある。

## 実行条件

- READMEの導入例はcondaまたはvenv、Dockerに対応。Windows向けvenv有効化手順があり、Stable版をWindowsに入れた場合はpywin32の追加が必要な場合があると記載。掲載された速度例の環境はUbuntu 22.04.3 LTS、RTX 4090、Core i9-13900K。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例に沿う場合、リポジトリをcloneし、Python 3.10環境を作成して、環境に合うPyTorchとStreamDiffusionをインストールする。次にDiffusersのStableDiffusionPipelineを読み込み、StreamDiffusionで包み、必要に応じてLCM LoRAやTiny VAEを設定してprepareを呼ぶ。テキストから画像の例ではwarmup後にstream.txt2img()を実行する。詳細なコマンドとコードはREADMEのInstallationおよびUsage Exampleを参照。

## 変更履歴

- 2026-12-25: 初回登録
