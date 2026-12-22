---
name: "sparse-decode-bench"
genre: "eval"
url: "https://github.com/topppg/sparse-decode-bench"
repo: "topppg/sparse-decode-bench"
license: "CC-BY-4.0"
stars: 0
language: "Python"
created: "2026-11-05"
updated: "2026-11-23"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 32
size_kb: 2645
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122480816433377340"]
fetched_at: "2026-12-22T10:43:07.123269+00:00"
---

# sparse-decode-bench

## 出来ること

- READMEによると、llama.cppのCUDA forkにページ単位のスパースdecodeを実装し、通常のGQA dense・MoEモデルでベンチマークしています。KV cache全体は保持したまま、各decode stepで先頭ページ、直近セル、高スコアのページを読む方式です。性能・品質の数値はREADMEの著者による測定報告で、独立した再測定はしていません。

## 目的・背景

- 長いコンテキストでのdecodeを高速化し、どの条件で効果が出るかを調べるベンチマークです。READMEは、スパースdecode単体ではprefillは変わらず、短い生成では効果が小さく、長い生成で効果が大きいと説明しています。また、KV cache全体をVRAMに保持するため、より長いコンテキストを収める仕組みではないとしています。

## 依存関係

- README記載の手順では、NVIDIA GPU、CUDA対応ビルド、llama.cpp fork、GGUF形式のモデルファイルを使います。モデル取得手順はREADME抜粋では確認できません。

## 実行条件

- READMEによると、NVIDIA GPUでCUDAを使い、全レイヤーとKV cacheをGPUに置いた単一シーケンスで実行します。条件を満たさない場合は、設定変数を使ったコンテキスト開始を拒否すると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順例：

```sh
git clone -b sparse-decode https://github.com/topppg/llama.cpp llama.cpp-sparse && cd llama.cpp-sparse
git checkout e7059e52a
cmake -B build -DGGML_CUDA=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build -j $(nproc) --target llama-completion llama-bench
```

```sh
LLAMA_SPARSE_DECODE=27648 ./build/bin/llama-completion -m model.gguf -c 131072 -fa on -ngl 99 -ctk q8_0 -ctv q8_0 -f long_prompt.txt -n 1024 -no-cnv
```

これはREADMEに掲載された実行例です。環境での再現性は確認していません。

## 変更履歴

- 2026-12-22: 初回登録
