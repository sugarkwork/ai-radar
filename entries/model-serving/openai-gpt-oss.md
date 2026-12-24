---
name: "openai/gpt-oss"
genre: "model-serving"
url: "https://github.com/openai/gpt-oss"
repo: "openai/gpt-oss"
license: "Apache-2.0"
stars: 20645
language: "Python"
created: "2025-06-23"
updated: "2026-10-29"
forks: 2234
open_issues: 187
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 10884
archived: false
flags: ["unverified"]
risk_notes: "READMEで確認できたのはモデルを16GBのメモリ内で実行できるという記述で、投稿の「16GB RAMのPCで動く」という表現の他の実行条件までは確認できない。オフライン利用の可否と条件は、取得されたREADME部分では確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/awe0_io/status/2133823229945098382"]
fetched_at: "2026-12-24T06:17:11.194404+00:00"
---

# openai/gpt-oss

## 出来ること

- gpt-oss-120bとgpt-oss-20bの推論に利用できる。READMEにはTransformers、vLLM、Ollama、LM Studioでの利用例と、PyTorch・Triton・Metalの参照実装が記載されている。READMEによると、120bは単一の80GB GPUに収まり、20bは16GBのメモリ内で動作する。モデルはHarmony形式で使う必要がある。

## 目的・背景

- READMEはgpt-ossを、推論、エージェントタスク、開発者向け用途を想定したOpenAIのopen-weightモデルシリーズと説明している。モデルは20bと120bの2種類。

## 依存関係

- READMEの例ではTransformers利用にPythonコードからPyTorchを使用し、vLLM例ではuvと指定バージョンのvLLMを使う。参照実装はPyTorch、Triton、またはApple Silicon向けMetalを利用する。

## 実行条件

- README記載の要件はPython 3.12。gpt-oss-120bは単一の80GB GPU、gpt-oss-20bは16GBのメモリ内で動作するとされる。PyTorch参照実装は最適化されておらず、教育目的で、少なくとも4台のH100 GPUを要すると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのOllama例では、Ollamaをインストールした後に `ollama pull gpt-oss:20b`、続けて `ollama run gpt-oss:20b` を実行する。120bはモデル名を `gpt-oss:120b` に置き換える。

## 変更履歴

- 2026-12-24: 初回登録
