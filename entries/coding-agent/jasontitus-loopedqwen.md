---
name: "Looped Qwen3.8-27B"
genre: "coding-agent"
url: "https://github.com/jasontitus/loopedqwen"
repo: "jasontitus/loopedqwen"
flags: ["unverified"]
risk_notes: "README記載の性能・メモリ数値は配布者の報告で、独立した再現確認はしていません。"
stars: 61
forks: 7
open_issues: 0
size_kb: 16717
language: "Python"
created: "2026-11-24"
updated: "2026-11-29"
archived: false
license: "MIT"
commits_30d: 83
commits_90d: 83
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/OLDPANN/status/2127028799472803923"]
fetched_at: "2026-11-30T01:35:54.843460+00:00"
---

# Looped Qwen3.8-27B

## 出来ること

- READMEによると、Qwen3.8-27Bに内部ループ推論を加え、MLX-ServeまたはvLLMで提供する実装です。Claude Code、Cursor、Clineなどから接続する手順も記載されています。

## 目的・背景

- 配布者は、より少ない<think>トークンで問題を解くことを目的に掲げ、複数ベンチマークの結果を掲載しています。数値はREADME上の報告であり、独立検証済みの結果ではありません。

## 依存関係

- READMEには、Apple Silicon向けのMLX/MLX-Serve経路と、NVIDIA GPU向けのCUDA/vLLM経路が記載されています。モデルと実行環境は選択した経路に応じて必要です。

## 実行条件

- README記載の案内では、Apple Silicon Mac向けに24 GB以上、NVIDIA GPU向けに48 GB以上を推奨しています。vLLMの例は80 GB以上でBF16、48 GBではFP8かつTP=1とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のMac向け導入例は `curl -fsSL https://raw.githubusercontent.com/jasontitus/loopedqwen/main/install_mac.sh | bash`、CUDA向けは `curl -fsSL https://raw.githubusercontent.com/jasontitus/loopedqwen/main/install_cuda.sh | bash` です。導入後はREADMEの接続例に従い、対応するチャットアプリやコーディングエージェントから接続します。

## 変更履歴

- 2026-12-04: 初回登録
