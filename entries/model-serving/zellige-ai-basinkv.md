---
name: "BasinKV"
genre: "model-serving"
url: "https://github.com/zellige-ai/basinkv"
repo: "zellige-ai/basinkv"
stars: 89
forks: 4
open_issues: 0
size_kb: 2704
language: "Python"
created: "2026-12-01"
updated: "2026-12-02"
archived: false
license: "unknown"
commits_30d: 15
commits_90d: 15
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/swarogan/status/2128128281228583139"]
fetched_at: "2026-12-02T20:23:09.587962+00:00"
---

# BasinKV

## 出来ること

- KVキャッシュの一部をGPU上の作業領域に保持し、残りをホストRAMまたはNVMeに置く。READMEではllama.cpp、SGLang、vLLM V1向けの統合を案内している。

## 目的・背景

- 長いコンテキストではKVキャッシュが増え、GPUメモリが制約になるという課題に対し、履歴をホストRAMまたはNVMeへオフロードする方式を提供する。

## 依存関係

- READMEに記載された対象エンジンはllama.cpp、SGLang、vLLM V1。エンジンごとに統合方法が異なり、llama.cppとSGLangでは特定コミットへのチェックアウトと配線スクリプトの適用例が示されている。

## 実行条件

- READMEのllama.cpp例はCUDAビルドを使用し、A100、RTX 30xx、L4／RTX 4090、H100、RTX 5090向けのCUDAアーキテクチャ番号を例示している。モデル、エンジン、コンテキスト長に応じた設定例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのllama.cpp例では、指定コミットのllama.cppを取得し、`integrations/llamacpp/apply_llamacpp_wiring.py`を適用してCUDAビルドした後、`llama-server`に`--oasiskv`とインデックス・量子化設定を指定して起動する。SGLangとvLLMにも個別の起動例がある。

## 変更履歴

- 2026-12-04: 初回登録
