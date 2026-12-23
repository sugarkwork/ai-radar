---
name: "CUDA Rust"
genre: "other"
url: "https://github.com/NVIDIA/cuda-rust"
repo: "NVIDIA/cuda-rust"
license: "Apache-2.0"
stars: 4446
language: "Rust"
created: "2026-04-22"
updated: "2026-12-21"
forks: 425
open_issues: 265
commits_30d: 69
commit_cadence: "daily"
commits_90d: 100
size_kb: 47346
archived: false
flags: ["unverified"]
risk_notes: "公式READMEは本プロジェクトを初期段階の研究プロジェクトと説明し、バグ、不完全な機能、API破壊的変更の可能性を挙げている。READMEに記載された機能と手順の実用性・再現性は独立確認していない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/shresthasriv/status/2135383133633777774"]
fetched_at: "2026-12-23T17:19:51.745072+00:00"
---

# CUDA Rust

## 出来ること

- 公式READMEによると、CUDA RustはRustでGPUカーネルを書くためのCUDAプラットフォーム。cuda-oxideは従来型SIMTモデル向けで、スレッド、ブロック、共有メモリなどを直接扱う。cutile-rsはCUDA Tileモデル向けで、タイル単位のテンソル計算を記述し、コンパイラが各アーキテクチャへの割り当てを決める。両方式のカーネルは同じストリーム上で共有デバイスバッファを使って連携できる。

## 目的・背景

- CUDA C++を避けたい人にもRustでGPUプログラミングを提供するという投稿者の紹介。公式READMEは、両モデルがRustの所有権規則をGPU起動境界まで拡張し、可変バッファを互いに重ならない領域に分け、カーネル処理中も借用を維持すると説明している。これはあらゆるGPU上のデータ競合をコンパイル時に検出するという保証ではない。cuda-oxideでは共有メモリ、バリア、非同期操作に対するLean 4のコンパイル時検証がプレビュー機能として案内されている。

## 依存関係

- 公式READMEの方式別ツールチェーン記載では、cuda-oxideはcargo oxideで管理する固定版stable Rust 1.99.1、cutile-rsはstable Rust 1.89以降を使用する。cuda-oxide側にはrustc-devとllvm-toolsも必要とされる。

## 実行条件

- cuda-oxideはRustからPTXへ事前コンパイルし、互換GPU向けにCUDAドライバーがPTXをコンパイルする。cutile-rsは初回起動時にRustからTile IRを経てcubinへJITコンパイルする。READMEは各方式のブックにセットアップ手順があると案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの案内に従い、CUDA Rust docsから利用方式を選び、cuda-oxideまたはcutile-rsのブックにあるインストール手順とガイドを参照する。ランタイムクレートの説明はcutile-rsのブックに掲載されている。

## 変更履歴

- 2026-12-23: 初回登録
