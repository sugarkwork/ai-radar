---
name: "ROSA (The ROS Agent)"
genre: "agent-framework"
url: "https://github.com/nasa-jpl/rosa"
repo: "nasa-jpl/rosa"
license: "Apache-2.0"
stars: 1711
language: "Python"
created: "2024-08-05"
updated: "2026-11-18"
forks: 195
open_issues: 12
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 306
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/hsianghui/status/2134722151660048705"]
fetched_at: "2026-12-21T05:57:50.703910+00:00"
---

# ROSA (The ROS Agent)

## 出来ること

- ROSAはROS 1およびROS 2システムに自然言語で問い合わせるためのAIアシスタントです。READMEの例では、publisherはあるがsubscriberがないトピックの一覧を問い合わせています。LangChainフレームワーク上に構築されています。

## 目的・背景

- ロボットとの自然言語による対話を通じて、ロボティクス開発をより利用しやすく効率的にすることを目指すとREADMEで説明されています。

## 依存関係

- READMEはLangChain上に構築されていると説明しています。

## 実行条件

- README記載の要件はPython 3.9以上およびROS Noetic以上です。TurtleSimデモにはDockerが必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは `pip3 install jpl-rosa` でインストールし、`from rosa import ROSA` で読み込みます。LLMを用意して `ROSA(ros_version=1, llm=llm)` を作成し、`agent.invoke("Show me a list of topics that have publishers but no subscribers")` のように問い合わせます。LLMの設定詳細はModel Configuration Wiki、TurtleSimデモの実行手順はTurtleSim Demo Guideを参照するよう案内されています。

## 変更履歴

- 2026-12-21: 初回登録
