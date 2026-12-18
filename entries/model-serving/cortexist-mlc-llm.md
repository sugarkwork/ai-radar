---
name: "MLC-LLM fork for Jetson AGX Xavier"
genre: "model-serving"
url: "https://github.com/cortexist/mlc-llm"
repo: "cortexist/mlc-llm"
license: "Apache-2.0"
stars: 8
language: "Python"
created: "2026-11-01"
updated: "2026-11-13"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 74
size_kb: 27548
archived: false
flags: ["unverified"]
risk_notes: "READMEの速度値はリポジトリ作者による測定報告です。タスク品質ベンチマークは実施されていません。投稿にあるQwen3.8の結果とUSB-C PD電源での安定稼働は、添付READMEでは確認できません。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/ai_hakase_/status/2121876364080882049"]
fetched_at: "2026-12-18T03:18:34.834044+00:00"
---

# MLC-LLM fork for Jetson AGX Xavier

## 出来ること

- READMEによると、このforkはJetson AGX Xavier 32GB上でJetPack 5 / CUDA 11.4を使い、NVIDIA Nemotron 3.5 Bolt E4BとGemma4 Unified 12Bを実行します。XavierのVolta GPU向けカーネルと投機的デコードを追加しています。

## 目的・背景

- XavierのVolta GPUでLLMを実行するため、キャッシュ済みページへのtensor-core attention、K/V-only prefill、4-bit projectionの最適化、複数draftによる投機的デコードなどを実装したとREADMEに記載されています。

## 依存関係

- README記載の実行環境はJetson AGX Xavier 32GB、JetPack 5、CUDA 11.4です。

## 実行条件

- README記載の測定はAGX Xavier 32GBで実施されています。Nemotronの11月7日構成ではMAXN・固定クロック、1 sequence、runtime context 1K、512-token prefill chunksを使用し、各プロンプトに128出力、warmup 1回、測定2回を行っています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはNemotron向けの全オプション設定として `deploy/xavier/xavier-full.conf`、Gemma4 12B向けとして `deploy/xavier/gemma4-12b-full.conf` を案内しています。ビルドと有効化の詳細はREADME内の「Build, enable and roll back」リンク先に記載されています。

## 変更履歴

- 2026-12-18: 初回登録
