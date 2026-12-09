---
name: "InferSSD"
genre: "model-serving"
url: "https://github.com/wici-ai/inferssd"
repo: "wici-ai/inferssd"
license: "Apache-2.0"
stars: 1228
language: "C++"
created: "2026-10-22"
updated: "2026-12-09"
forks: 136
open_issues: 61
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 51873
archived: false
flags: ["unverified"]
risk_notes: "投稿者は特定のMacBook ProとDGX Sparkでの速度を報告しているが、添付READMEで該当する測定条件・結果を確認できていないため未確認。モデルの実用性・再現性も未確認。README記載の対応状況は、macOSがMetal、Windows 10/11がCUDA（Vulkan・ROCmは開発中）、LinuxがCUDA（ROCm・Vulkanは開発中）。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/Ryrenz/status/2121060985129550116"]
fetched_at: "2026-12-09T07:44:16.105665+00:00"
---

# InferSSD

## 出来ること

- 公式READMEは、InferSSDが標準GGUFファイルをSSDから読み込んで大規模なMoEモデルを実行し、ブラウザチャットとOpenAI互換APIを提供すると説明している。READMEにはDeepSeek-V4.1-Flash-1017、Muse-Spark-Open、Qwen系列、Gemma4 E4Bなどのモデル名が掲載されている。投稿者はDeepSeek-V4.1-Flashを実行した際の速度を報告しているが、その数値は独立に確認された測定結果として扱わない。

## 目的・背景

- モデル全体をRAMやVRAMに載せず、重みをSSDに置いて必要に応じて読み込むことで、大規模MoEモデルを実行することを目指すツール。これは公式READMEの説明であり、投稿者は大規模モデルを個人のMacBook Proで動かせると述べている。

## 依存関係

- 公式READMEはllama.cppを基盤としていると記載。標準GGUFファイルを使用する。

## 実行条件

- README記載の対応状況は、macOS（Metal）、Windows 10/11（CUDA。Vulkan・ROCmは開発中）、Linux（CUDA。ROCm・Vulkanは開発中）。必要なモデルファイルの容量はモデルと量子化形式によって異なり、READMEの一覧には数百GB級のファイルもある。投稿者はAPIに認証がないため外部公開に注意するよう述べているが、添付READMEではAPI認証の有無を確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEで確認できる範囲では、対応するGGUFモデルファイルを用意し、InferSSDで読み込んで実行する。具体的なインストール・起動コマンドは、提供されたREADME本文から確認できない。

## 変更履歴

- 2026-12-09: 初回登録
