---
name: "vllm-redshift"
genre: "model-serving"
url: "https://github.com/abhinand5/vllm-redshift"
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはGitHub API上でunknownです。README掲載の性能・品質値は独立検証済みとは確認できません。 GitHub APIでライセンスを確認できていません。"
repo: "abhinand5/vllm-redshift"
stars: 14
forks: 4
open_issues: 2
size_kb: 2141
language: "Python"
created: "2026-11-21"
updated: "2026-12-10"
archived: false
license: "unknown"
commits_30d: 8
commits_90d: 31
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2124700977076854977"]
fetched_at: "2026-12-27T08:01:55.494023+00:00"
---

# vllm-redshift

## 出来ること

- READMEによると、Radeon RDNA4（gfx1201）向けのHIP・Tritonカーネルやメモリ管理を含むvLLMポートを提供し、Qwen4-35B-A3BとInkling-2-Miniを対象にしています。OpenAI互換のDockerイメージも案内されています。

## 目的・背景

- READMEは、上流vLLMの新しいモデル対応がNVIDIA Hopper／BlackwellやAMD MI355Xなどに限られ、コンシューマー向けRDNA4で利用しにくい状況を解消する目的を説明しています。

## 依存関係

- READMEにはDockerイメージのビルド・起動手順があります。抜粋範囲では、必要な依存関係の完全な一覧は確認できません。

## 実行条件

- READMEは、対象モデルごとにRadeon AI PRO R9700（32 GB）を記載し、Qwen4-35B-A3BではBlackwell sm_120をBetaとして記載しています。記載された実行条件の全容は抜粋から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`git clone --recursive https://github.com/abhinand5/vllm-redshift && cd vllm-redshift`で取得し、Qwen4-35B-A3Bの場合は` scripts/build-image.sh qwen4-35b-a3b`でイメージをビルド、`MODEL_DIR=~/models/Qwen4-35B-A3B-RedShift-6bpw scripts/serve.sh qwen4-35b-a3b`で起動します。モデルファイルの配置など追加条件があります。

## 変更履歴

- 2026-12-27: 初回登録
