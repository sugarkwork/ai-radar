---
name: "rLLM"
genre: "agent-framework"
url: "https://github.com/rllm-org/rllm"
repo: "rllm-org/rllm"
license: "Apache-2.0"
stars: 5962
language: "Python"
created: "2025-01-26"
updated: "2026-12-18"
forks: 656
open_issues: 243
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 4
size_kb: 143203
archived: false
flags: ["unverified"]
risk_notes: "実際の環境での動作・再現性は未確認です。READMEのPython API例には `api_key=[redacted]\")` と読める不正なコード片が含まれているため、そのまま実行できる手順としては扱えません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2134065593934610778"]
fetched_at: "2026-12-23T02:59:07.255849+00:00"
---

# rLLM

## 出来ること

- 公式READMEは、rLLMを言語エージェントの強化学習用オープンソースフレームワークと説明しています。Claude Code、Codex、mini-swe-agentなどのCLIハーネス、Docker・Daytona・Modal・ローカルの実行環境、verl・tinker・Fireworksの訓練バックエンドを挙げ、同じエージェントコードを評価と訓練に使えるとしています。GRPO、REINFORCE、RLOO、SFTなどの手法と、60以上のベンチマーク統合もREADMEの説明です。

## 目的・背景

- READMEによると、エージェントの実行トレースから報酬を計算し、モデルを更新する強化学習パイプラインを提供します。モデルゲートウェイがLLM呼び出しのtoken IDとlogprobを取得し、Episode・Trajectory・Stepに整理する設計と説明されています。性能や費用に関する独立した実測根拠は確認していません。

## 依存関係

- READMEの基本インストール例は `uv pip install "rllm @ git+https://github.com/rllm-org/rllm.git"` です。この構成にはtinkerバックエンド用の依存関係が含まれると記載されています。verl用は `rllm[verl]`、Fireworks用は `rllm[fireworks]` の追加指定例があります。

## 実行条件

- READMEはPython 3.11以上を要求しています。CLI例ではモデルプロバイダーを `rllm model setup` で設定した後、`rllm eval gsm8k` と `rllm train gsm8k` を実行します。バックエンドやプロバイダーのアカウント条件、各サンドボックスの追加設定はこのREADME抜粋からは確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のCLI手順は、(1) `uv pip install "rllm @ git+https://github.com/rllm-org/rllm.git"`、(2) `rllm model setup`、(3) `rllm eval gsm8k`、(4) `rllm train gsm8k` です。これはREADMEに記載された手順で、実環境での実行確認はしていません。Python API例はAPIキー行が崩れたコードとして提供されているため、修正済みの実行可能な例とはみなしません。

## 変更履歴

- 2026-12-23: 初回登録
