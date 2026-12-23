---
name: "How Duco transforms financial data automation with Amazon Bedrock AgentCore"
genre: "agent-framework"
url: "https://aws.amazon.com/blogs/machine-learning/how-duco-transforms-financial-data-automation-with-amazon-bedrock-agentcore/"
published: "2026-11-16"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/junya108/status/2122812072534892565"]
fetched_at: "2026-12-23T07:44:06.750063+00:00"
---

# How Duco transforms financial data automation with Amazon Bedrock AgentCore

## テーマ

- 金融データ処理におけるAmazon Bedrock AgentCoreの導入事例。テナント別のRuntimeとGateway、MCPサービスへの認可、必要時だけツール定義を読み込む設計を紹介する。

## 著者の主張

- 著者らによると、Ducoはload_skill、find_tool、invoke_toolの3つのメタツールを実装し、ツールの詳細を必要時に取得する構成に変更した。計画、推論、ルーティング、要約に異なるモデルを割り当てている。著者らはコンテキスト量を約20万から約2万トークンに削減し、照合処理の導入を10倍高速化したと報告している。

## 裏取り・注意点

- AWS公式記事で構成と報告値を確認した。効果は著者の報告であり、独立実測ではない。導入費用や評価条件の詳細は記事から確定できない。unverified。実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- AWS Machine Learning Blog、Rob Gates、Suraj Hinduja、H. Jafari、Martin Reah、2026-11-16。https://aws.amazon.com/blogs/machine-learning/how-duco-transforms-financial-data-automation-with-amazon-bedrock-agentcore/

## 変更履歴

- 2026-12-23: 初回登録
