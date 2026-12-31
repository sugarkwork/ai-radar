---
name: "MiniCPM5-15B-A2.5B"
genre: "model-serving"
url: "https://github.com/OpenBMB/MiniCPM"
repo: "OpenBMB/MiniCPM"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "投稿にあるvLLMの起動コマンド、長文コンテキスト、速度・ベンチマーク値は投稿本文の記述。添付READMEの範囲ではコマンドの実行条件や各数値の測定条件を確認できない。モデル配布物自体の利用条件はこのREADME抜粋から確認できないため、リポジトリのApache-2.0表記をモデルの利用条件として扱わない。"
stars: 12287
forks: 857
open_issues: 30
size_kb: 192861
language: "Python"
created: "2024-01-29"
updated: "2026-12-14"
archived: false
commits_30d: 13
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/TiagerBao/status/2138392860655497223"]
fetched_at: "2026-12-31T05:20:15.242429+00:00"
---

# MiniCPM5-15B-A2.5B

## 出来ること

- 公式READMEはMiniCPM5-15B-A2.5Bを端末上のエージェント向け疎なMixture-of-Expertsモデルとして紹介し、Codex、Claude Code、DeepSeek Harness、WorkBuddyとの互換性を記載している。一般作業エージェントおよびコーディングエージェント用途を掲げている。これらは作者による説明で、独立した動作検証ではない。

## 目的・背景

- READMEでは、スマートフォンやPCでローカル推論し、利用者のデータを端末内に保つエージェント用途を掲げている。

## 依存関係

- 添付READMEの確認範囲では、投稿にあるvLLM起動例を実行するための依存パッケージや追加設定を確認できない。

## 実行条件

- READMEは端末上のローカル推論を用途として説明し、GGUF配布物をllama.cpp／Ollama／LM Studio向け、MLX 4bit配布物をApple Silicon向けとして案内している。投稿にはvLLM起動コマンドがあるが、必要な環境・対応版などの条件は添付READMEの確認範囲では未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 投稿本文に記載された起動例：`vllm serve openbmb/MiniCPM5-15B-A2.5B --enable-auto-tool-choice --tool-call-parser minicpm5 --reasoning-parser qwen3`。このコマンドの実行や再現性は確認していない。

## 変更履歴

- 2026-12-31: 初回登録
