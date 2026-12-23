---
name: "How LoanPro built an agentic AI loan servicing assistant with Amazon Bedrock AgentCore"
genre: "article"
url: "https://aws.amazon.com/blogs/machine-learning/how-loanpro-built-an-agentic-ai-loan-servicing-assistant-with-amazon-bedrock-agentcore/"
published: "2026-11-17"
flags: ["low-quality"]
risk_notes: "入力投稿の取得済み本文では1番目がDucoの記事だが、identityはLoanProの記事を指定している。指定URLの内容を確認して登録した。両記事の内容は混同していない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/junya108/status/2122812072534892565"]
fetched_at: "2026-12-23T07:50:32.503641+00:00"
---

# How LoanPro built an agentic AI loan servicing assistant with Amazon Bedrock AgentCore

## テーマ

- 融資管理サービスLoanProが、Amazon Bedrock、AgentCore、Strands Agents SDKを使って担当者向けの支援システムを構築した事例。データ取得・要約とアクション選択を専門エージェントに分け、composerが振り分けと回答の統合を行う。

## 著者の主張

- 著者によると、AgentCore GatewayとLambdaで既存APIをMCPツールとして公開し、SSO署名の検証、ロールベースのアクセス制御、監査ログを組み合わせた。専門家がラベル付けした150アカウントで評価し、99%の精度目標を達成したという。通話時間はAllCloudの事例で最大15%短縮、内部チケット数はLoanProによると約8%減少した。

## 裏取り・注意点

- 記事の実装構成と評価方法を確認した。成果の数値は著者や関係企業の報告で、独立実測ではない。記事にはデータ選定、プロンプト調整、権限制御、評価の進め方があるが、環境を再現する完全な設定やコードは掲載されていない。実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- AWS Artificial Intelligence Blog。Mariah Miller（AWS）と Colin Terry（LoanPro）の共同執筆、2026年11月17日公開。https://aws.amazon.com/blogs/machine-learning/how-loanpro-built-an-agentic-ai-loan-servicing-assistant-with-amazon-bedrock-agentcore/

## 変更履歴

- 2026-12-23: 初回登録
