---
name: "SenseNova-U1"
genre: "image-gen"
url: "https://github.com/OpenSenseNova/SenseNova-U1"
repo: "OpenSenseNova/SenseNova-U1"
license: "Apache-2.0"
stars: 7236
language: "Python"
created: "2026-04-17"
updated: "2026-12-25"
forks: 549
open_issues: 25
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 60
size_kb: 747968
archived: false
flags: ["unverified"]
risk_notes: "美的品質10%向上は主観的なユーザー評価、文字精度7%向上はUltraTextBenchの密なインフォグラフィック課題で自己修正を単一生成と比較した相対平均値としてREADMEに記載。独立検証済みの一般的性能とは扱わない。READMEのQuick startはLinux、CUDA GPU、Python 3.11を前提にし、24GB GPUメモリ・64GB RAMはbalanced構成の目安。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mapte_fireball/status/2125153269240783140"]
fetched_at: "2026-12-28T01:20:19.744485+00:00"
---

# SenseNova-U1

## 出来ること

- SenseNova-U1.6は画像の生成・編集に対応する画像生成モデル。READMEによると、生成したインフォグラフィックをプロンプトと照合し、文字の誤りを修正する自己修正機能を持つ。4ステップ／8ステップLoRA、FP8・INT8変換、Q4_0・Q6_K・Q8_0のGGUF変換も案内されている。

## 目的・背景

- SenseNova-UはNEO-unifyに基づくマルチモーダルモデル系列。U1.6は美的表現と創作、およびテキストと画像を交互に生成する自己修正に重点を置くとREADMEに記載。

## 依存関係

- Quick startではuv、Python 3.11、CUDA対応GPUを使う。依存パッケージはリポジトリ内のuv.lockに基づき`uv sync --locked`で導入する手順。

## 実行条件

- READMEの標準Quick startはLinuxとCUDA GPUを前提とし、balanced構成の目安はGPUメモリ24GB・システムRAM 64GB、モデル用ディスク約35GB。AMD Radeon GPUでのLinux ROCm手順も別ガイドとして案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載手順：リポジトリをcloneし、`uv sync --locked --python 3.11`で環境を用意。Hugging Faceから`SenseNova-U1.6-8B-MoT`を取得し、`examples/t2i/inference.py`をモデルパス、プロンプト、`--bucket 4m`、`--aspect_ratio 1:1`、`--num_steps 50`、`--vram_mode balanced`、`--attn_backend sdpa`、出力先を指定して実行する。

## 変更履歴

- 2026-12-28: 初回登録
