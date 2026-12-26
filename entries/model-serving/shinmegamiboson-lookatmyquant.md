---
name: "LookAtMyQuant"
genre: "model-serving"
url: "https://github.com/ShinMegamiBoson/lookatmyquant"
repo: "ShinMegamiBoson/lookatmyquant"
license: "MIT"
stars: 1546
language: "Python"
created: "2026-10-31"
updated: "2026-12-24"
forks: 119
open_issues: 22
commits_30d: 75
commit_cadence: "daily"
commits_90d: 100
size_kb: 106288
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるInkling 2 Miniの4種類のビルド、HumanEvalの数値、必要メモリ、Mac限定という条件は、添付README内で確認できない。投稿者の報告として扱い、独立確認済みの性能値とは区別する。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/neuronxwhite/status/2124351412192923998"]
fetched_at: "2026-12-26T19:29:38.096981+00:00"
---

# LookAtMyQuant

## 出来ること

- READMEによると、モデルの各部分の量子化による出力変化をフル精度モデルとのKLダイバージェンスで測定し、指定サイズ内で影響を抑える量子化コンパイラを提供する。Apple Silicon（MLX）、NVIDIA GPU（CUDA）、iOS/macOS（Swift）向けのランタイムが記載されている。

## 目的・背景

- READMEでは、モデルを小さなサイズに収めながら出力への影響を抑えることを目的として説明している。低ビットの推論モデル向けに、思考トレースを使った較正重み付けと段階的なサイズ割り当てを加える手法も記載されている。

## 依存関係

- READMEの確認範囲では、利用に必要な依存パッケージの一覧は確認できない。

## 実行条件

- READMEにはApple Silicon（MLX）、NVIDIA GPU（CUDA）、iOS/macOS（Swift）向けの対応が記載されている。個別モデルや実行方法ごとの必要メモリなどは対象により異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 投稿では `pip install git+https://t.co/C0JXrloe6P` と案内されている。添付READMEの確認範囲ではこのインストール手順を照合できないため、投稿者の案内として記載。

## 変更履歴

- 2026-12-26: 初回登録
