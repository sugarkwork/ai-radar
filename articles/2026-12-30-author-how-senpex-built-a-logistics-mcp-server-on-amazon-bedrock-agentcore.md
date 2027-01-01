---
name: "How Senpex built a logistics MCP server on Amazon Bedrock AgentCore"
genre: "article"
url: "https://aws.amazon.com/blogs/machine-learning/how-senpex-built-a-logistics-mcp-server-on-amazon-bedrock-agentcore/"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "本番稼働や回答時間などの成果はAWS記事中のSenpexおよびNew Math Dataの報告で、独立測定として確認したものではない。記事は手順の概説で、完全な再現用コードや設定一式は示していない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ren_ai_coach/status/2138980694164427209"]
fetched_at: "2027-01-01T21:39:53.112719+00:00"
---

# How Senpex built a logistics MCP server on Amazon Bedrock AgentCore

## テーマ

- Amazon Bedrock AgentCore上に物流向けMCPサーバーを構築し、自然言語による運用データ照会とドライバー実績レポートの生成を提供するSenpex事例。

## 著者の主張

- AWSとNew Math Dataの著者は、FastMCP製サーバーをDockerコンテナとしてAgentCore Runtimeへ配置し、Auth0連携のOAuth認証、読み取り専用MCPツール、RedshiftへのSQL照会、日次・週次・月次のドライバー評価レポート生成を組み合わせたと説明する。記事では、運用質問への回答が従来の推定30〜60分から60秒未満になったと報告している。

## 裏取り・注意点

- 記事には、構成要素、リクエストの流れ、実装上の設定が記載されており、事例の技術手順を知る一次資料として有用。回答時間や本番稼働などの成果は記事内の顧客・導入側報告として扱い、独立測定とは区別する。完全な再現用コードや設定一式は記事に掲載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- AWS公式記事。著者: Prachi Doshi、Arturo Ochoa Gonzalez、Noor Sabahi。公開日: 2026-12-30。

## 変更履歴

- 2027-01-01: 初回登録
