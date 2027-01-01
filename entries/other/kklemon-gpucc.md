---
name: "gpucc"
genre: "other"
url: "https://github.com/kklemon/gpucc"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はCPUが解析処理をしないと述べるが、READMEによると複雑なディレクティブ／ラベルを含むGNU inline asmの約8%はホストCPU上でアセンブルされる。したがって「全コンパイル処理がGPU上」とする解釈とは食い違う。 READMEではGNU inline asmの一部（約8%）をホストCPU上で処理すると説明しており、投稿の「CPUは解析をしない」という記述は、全処理がGPU上という印象を与える点で不正確です。README記載の性能値はリポジトリ作者の報告で、独立実測ではありません。実験段階で、本番ビルド用途には推奨されていません。"
repo: "kklemon/gpucc"
stars: 1184
forks: 90
open_issues: 21
size_kb: 3090
language: "Cuda"
created: "2026-12-25"
updated: "2027-01-01"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/OLDPANN/status/2138960872219508750"]
fetched_at: "2027-01-01T13:07:35.921660+00:00"
---

# gpucc

## 出来ること

- CUDAで書かれた実験的なC99 / GNU-Cコンパイラ。前処理、字句解析、構造インデックス、宣言・型解析、構文解析、IR最適化、レジスタ割り当て、x86-64コード生成、ELF64オブジェクト出力をGPU上で行う。READMEはSQLite、FFmpeg、Linuxカーネル等のコンパイル例と性能値を掲載しているが、これらは作者の報告。

## 目的・背景

- 実際のCコードベースをGPU上でコンパイルできる範囲を調べるための概念実証として開発された。READMEは実験段階であり、本番ビルド向けのGCC / Clang代替ではないと説明している。

## 依存関係

- ビルドにはCUDA Toolkit（nvcc）とホストCコンパイラ（cc / gcc）が必要。リンクにもホストCコンパイラを使う。

## 実行条件

- Linux x86_64、NVIDIA GPU、CUDA Toolkitが必要。READMEではsm_75以降でのテストを記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリで `make -j$(nproc)` を実行してビルドし、`./build/gpucc hello.c -o hello && ./hello` でCプログラムをコンパイルして実行する。

## 変更履歴

- 2027-01-01: 初回登録
