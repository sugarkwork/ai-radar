---
name: "Faiss"
genre: "rag"
url: "https://github.com/facebookresearch/faiss"
repo: "facebookresearch/faiss"
license: "MIT"
stars: 42041
language: "C++"
created: "2017-02-07"
updated: "2026-12-04"
forks: 4700
open_issues: 422
commits_30d: 79
commit_cadence: "daily"
commits_90d: 100
size_kb: 302075
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/tokufxug/status/2120703916606415024"]
fetched_at: "2026-12-05T02:15:27.061523+00:00"
---

# Faiss

## 出来ること

- 密ベクトルの類似検索とクラスタリングを行うライブラリ。L2距離、内積、正規化ベクトルの内積によるコサイン類似度を扱う。CPU・GPUの検索インデックスを提供し、e-meansはk-meansより少ない学習エポックで低い損失に達するとREADMEは説明している。

## 目的・背景

- 大規模なベクトル集合からの検索を効率化し、検索時間・検索品質・メモリ使用量などのトレードオフを選べるようにする。

## 依存関係

- BLAS実装が必要。GPUサポートにはCUDAまたはAMD ROCm、PythonインターフェースとcuVSバックエンドは任意。

## 実行条件

- C++実装で、Python/NumPyラッパーを備える。CMakeでコンパイルでき、Anaconda向けの事前コンパイル済みパッケージも案内されている。GPU機能を使う場合は対応するGPUバックエンドが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはAnacondaのfaiss-cpu、faiss-gpu、faiss-gpu-cuvsパッケージを案内している。詳細な導入手順はINSTALL.mdを参照。

## 変更履歴

- 2026-12-05: 初回登録
