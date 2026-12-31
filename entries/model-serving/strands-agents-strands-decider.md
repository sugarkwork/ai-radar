---
name: "Strands Decider"
genre: "model-serving"
url: "https://github.com/strands-agents/strands-decider"
repo: "strands-agents/strands-decider"
license: "Apache-2.0"
stars: 1407
language: "Python"
created: "2026-09-29"
updated: "2026-12-31"
forks: 155
open_issues: 61
commits_30d: 37
commit_cadence: "daily"
commits_90d: 100
size_kb: 34495
archived: false
flags: ["unverified"]
risk_notes: "READMEのベンチマーク値や性能説明は配布元の記載であり、独立した実測として確認したものではない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2125937629262971132"]
fetched_at: "2026-12-31T07:41:10.716668+00:00"
---

# Strands Decider

## 出来ること

- 選択肢から選ぶ、Yes/No形式で判定する、尺度上でスコアを付ける処理を提供する。CLIから質問する方法と、サーバーを起動してHTTPリクエストを送る方法がREADMEに記載されている。

## 目的・背景

- READMEでは、任意の文章を生成するLLMと異なり、選択肢の選定や評価に特化したdecision modelとして説明されている。エージェントのワークフロー内の判断用途を想定している。

## 依存関係

- `pip install strands-decider` によるCLIのインストール手順が記載されている。

## 実行条件

- READMEの例では `strands-decider-E2B-gemma4-v2-2611` を使用し、24 GB GPUに収まりCPUでもサーブできると説明されている。デバイス指定用に `cuda`、`mps`、`cpu` extras が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install strands-decider` を実行する。2. `strands-decider ask StrandsAgents/strands-decider-E2B-gemma4-v2-2611 --state "Help! My payouts have been failing for 3 days! " --choice "Which team should handle this?=billing,sales,retail"` のようにCLIで質問する。HTTPで利用する場合は `strands-decider serve StrandsAgents/strands-decider-E2B-gemma4-v2-2611 --port 8000` でサーバーを起動する。

## 変更履歴

- 2026-12-31: 初回登録
