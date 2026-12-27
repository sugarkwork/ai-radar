---
name: "hridaya423/llama.cpp — Inkling 2 Mini 向け llama.cpp フォーク"
genre: "model-serving"
url: "https://github.com/hridaya423/llama.cpp"
repo: "hridaya423/llama.cpp"
license: "MIT"
stars: 0
language: "C++"
created: "2026-11-21"
updated: "2026-11-22"
forks: 0
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 508480
archived: false
flags: ["unverified"]
risk_notes: "READMEは `inkling-fast` ブランチで Inkling 2 Mini が12 GB GPU上で51–64 tok/sと述べているが、これはリポジトリ作者側の記載であり、独立した実測結果ではない。添付READMEだけでは当該ブランチの手順、実行条件、性能を確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2124642085621907793"]
fetched_at: "2026-12-27T07:02:33.144288+00:00"
---

# hridaya423/llama.cpp — Inkling 2 Mini 向け llama.cpp フォーク

## 出来ること

- READMEでは、幅広いハードウェアでLLMおよびマルチモーダルLLM（MLLM）の推論をローカルまたはクラウド上で実行することを主な目的としている。作者のREADMEは `inkling-fast` ブランチについて、Inkling 2 Miniを12 GB GPUで51–64 tok/sで実行すると記載している。

## 目的・背景

- llama.cppを基盤にしたC/C++のLLM推論プロジェクト。投稿はInkling 2 Mini向けのカスタムフォーク、セットアップガイド、事前ビルド版Windowsリリース、GGUF/mmprojモデルリポジトリを案内している。

## 依存関係

- READMEはプロジェクトがggmlライブラリ上に構築されていると説明している。個別の依存パッケージ一覧は添付READMEから確認できない。

## 実行条件

- READMEは幅広いハードウェアでの推論を目標としている。投稿にはsm_89向け事前ビルド版Windowsリリースとの記載があるが、添付READMEだけでは対応GPU、OS要件、追加の実行条件を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある一般的な導入方法は、インストールスクリプト、llama.app、Docker、リリース済みバイナリ、またはソースからのビルド。モデル実行例は `llama cli -hf ggml-org/Qwen3.5-0.8B-GGUF`、APIサーバー起動例は `llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF`。これらはREADMEの一般的なllama.cpp手順で、投稿が案内するInkling向けブランチ固有のセットアップ手順とは確認できていない。

## 変更履歴

- 2026-12-27: 初回登録
