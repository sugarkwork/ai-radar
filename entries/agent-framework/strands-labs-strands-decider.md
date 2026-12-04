---
name: "Strands Decider"
genre: "agent-framework"
url: "https://github.com/strands-labs/strands-decider"
repo: "strands-labs/strands-decider"
license: "Apache-2.0"
stars: 1307
language: "Python"
created: "2026-09-29"
updated: "2026-11-26"
forks: 144
open_issues: 74
commits_30d: 36
commit_cadence: "daily"
commits_90d: 73
size_kb: 33899
archived: false
flags: ["unverified"]
risk_notes: "README記載の精度・信頼度・レイテンシ・対応ハードウェアの数値は配布者の説明であり、独立した実測ではない。機能や数値はモデルの版や実行環境によって異なる。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/RoundtableSpace/status/2120112986274881756"]
fetched_at: "2026-11-28T12:17:52.472129+00:00"
---

# Strands Decider

## 出来ること

- 選択肢から選ぶ（choice）、Yes/Noの傾向を数値化する（noul）、選択肢を尺度として評価する（score）意思決定モデル。CLIからの質問と、HTTPサーバー経由のリクエストに対応する。READMEでは、複数の質問を一度のコマンドでまとめて扱う例も示されている。

## 目的・背景

- READMEは、任意の文章を生成するLLMと従来型の分類器の間に位置する「decision model」として説明している。Strands Agents SDKで構築したエージェントワークフロー内の判断を用途として挙げている。

## 依存関係

- READMEの最短導入例は `pip install strands-decider`。モデルはHugging Face上のStrandsAgents配布モデルを指定して利用する例がある。

## 実行条件

- READMEの例ではv2の最小モデルを使用し、24 GB GPUに収まり、CPUでもサーブできるとしている。CUDA・MPS・CPU向けのextrasが記載されている。Apple siliconのMLX実行例はv1 Qwen3.5モデル向け。ハードウェアやモデルで出力値が異なる旨も説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install strands-decider` でCLIを導入。2. `strands-decider ask StrandsAgents/strands-decider-E2B-gemma4-v2-2611 --state "Help! My payouts have been failing for 3 days!" --choice "Which team should handle this?=billing,sales,retail"` のようにモデルと質問を指定。3. HTTPで利用する場合は `strands-decider serve StrandsAgents/strands-decider-E2B-gemma4-v2-2611 --port 8000` でサーバーを起動し、README記載の `/v1/systemone` APIへJSONを送る。

## 変更履歴

- 2026-12-04: 初回登録
