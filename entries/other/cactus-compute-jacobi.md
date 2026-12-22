---
name: "Jacobi"
genre: "other"
url: "https://github.com/cactus-compute/jacobi"
repo: "cactus-compute/jacobi"
license: "Apache-2.0"
stars: 6215
language: "Rust"
created: "2025-04-23"
updated: "2026-12-20"
forks: 518
open_issues: 112
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 11
size_kb: 1040916
archived: false
flags: ["unverified"]
risk_notes: "投稿の約99%削減はREADME掲載の特定のMoE構成におけるオプティマイザー状態の比較値。総メモリ使用量の99%削減を意味しない。小規模モデルや計算律速の処理では射影の負荷で遅くなる場合があり、長期学習では低ランク更新がFull AdamWに劣る可能性がある。unverified。実用性・再現性は独立検証していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2134503317867008068"]
fetched_at: "2026-12-21T09:50:49.313288+00:00"
---

# Jacobi

## 出来ること

- Rustでモデルを定義し、自動微分、JITコンパイル、AdamWによる学習を記述できる。READMEによるとXLA/PJRT経由でCPU、CUDA・ROCm GPU、TPUを対象とし、Apple SiliconではMetalとネイティブAMX/SME2による高速化を提供する。EfficientAdamWはメモリや通信が制約となる学習向けの低ランク最適化を提供する。

## 目的・背景

- Rustで大規模なモデル学習と推論を行うためのフレームワーク。旧Cactus推論エンジンのリポジトリを移行し、履歴を保持していると作者は説明している。READMEのDeepSeek-V4-Flash 16層の比較では、Rank-32 EfficientAdamWのGPU当たりの状態は0.60 GB、Full AdamWは62.56 GBと報告されている。

## 依存関係

- READMEはRustとXLA/PJRTを基盤として挙げている。Hugging Face、ONNX、Safetensors、NumPy、Candleとの連携を記載している。各連携に必要な追加パッケージやバージョンはREADMEでは不明。

## 実行条件

- 対象ハードウェアとしてCPU、CUDA・ROCm GPU、TPU、Apple Siliconを記載。OS、Rustの最低バージョン、各バックエンドの具体的なランタイム要件はREADMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、プロジェクトで `cargo add jacobi` を実行する。`use jacobi::prelude::*;` を読み込み、`#[module]` と `Linear` でモデルを定義する。`jit` 内で `value_and_grad` と `nn::mse_loss` を使って勾配を求め、`o.step(&mut m, &grads)` で更新する。掲載例にはモデル・入力・教師データの初期化は含まれていない。

## 変更履歴

- 2026-12-22: 初回登録
