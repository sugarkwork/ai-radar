---
name: "llama-cpp-rdna-boosts"
genre: "model-serving"
url: "https://github.com/stew675/llama-cpp-rdna-boosts"
repo: "stew675/llama-cpp-rdna-boosts"
license: "MIT"
flags: ["unverified"]
risk_notes: "READMEにある性能・効果の説明は作者による記述で、独立した実機検証や再現性は確認していない。"
stars: 636
forks: 49
open_issues: 2
size_kb: 240149
language: "Shell"
created: "2026-08-25"
updated: "2026-12-26"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2123960850134311237"]
fetched_at: "2026-12-26T07:56:24.916405+00:00"
---

# llama-cpp-rdna-boosts

## 出来ること

- READMEによると、llama.cpp向けのRDNA最適化パッチ集。MTPデコード、chunked GDN prefill、BF16 KV、WMMA Flash Attention、fused MoE、k-quant decodeなどを含むと説明されている。

## 目的・背景

- AMD RDNA向けの性能改善を目的とするパッチ集。READMEは、上流llama.cppの指定コミットを基点にパッチを適用する構成で、上流の更新に合わせて再同期すると説明している。

## 依存関係

- README記載の手順では、基点となるllama.cppのクリーンなチェックアウトと、このリポジトリのパッチ適用スクリプトを使う。別の利用方法として、作者のllama.cppリポジトリのrdna-boostsブランチをビルドする方法、ROCmコンテナを使う方法も記載されている。

## 実行条件

- READMEはgfx1100（RDNA3）、gfx1150/gfx1151（RDNA3.5）、gfx1200/gfx1201（RDNA4）をサポート対象、gfx1030（RDNA2）をbest effortとしている。パッチ適用手順はREADME記載時点の基点コミット8e821c729をチェックアウトして実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp`、`git checkout 8e821c729`、続けて `bash <path-to-this-repo>/scripts/apply-all.sh .` を実行する。これはREADMEに書かれた手順であり、実行確認はしていない。

## 変更履歴

- 2026-12-26: 初回登録
