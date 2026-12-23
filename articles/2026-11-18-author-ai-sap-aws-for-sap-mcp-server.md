---
name: "AI エージェントをより SAP の身近に: AWS for SAP MCP Server の新機能"
genre: "article"
url: "https://aws.amazon.com/jp/blogs/news/bringing-ai-agents-closer-to-sap-whats-new-in-aws-for-sap-mcp-server/"
published: "2026-11-18"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/mamoru125/status/2122885892193059046"]
fetched_at: "2026-12-23T10:43:10.536120+00:00"
---

# AI エージェントをより SAP の身近に: AWS for SAP MCP Server の新機能

## テーマ

- Amazon Bedrock AgentCore 上で AWS for SAP MCP Server を使い、AI エージェントから SAP の業務データに接続するための機能と設定方針を紹介する。SuccessFactors、OData V4、認証、実行環境、リージョンの更新を扱う。

## 著者の主張

- AWS は Custom Catalog による SuccessFactors 接続、OData V4 の公開、Entra ID と OBO によるアイデンティティ伝播、AgentCore Runtime V2 対応を説明している。OData の $apply、$filter、$orderby、$expand を使った取得や集計により、通信回数やトークン消費を抑えられるとしている。

## 裏取り・注意点

- 記事では SuccessFactors の接続時に Custom Catalog を使い、必要なサービスに限定し、必要時以外は書き込みツールを無効にして専用の最小権限ユーザーを使用するよう推奨している。CloudFormation で展開後、Amazon Quick または Strands Agents SDK などのエージェントを接続する。展開前には対象リージョンで AgentCore Runtime と Identity の提供状況を確認する。公式ガイドでは MCP 接続と SAP S/4HANA、ECC、SuccessFactors の OData V2/V4 対応を確認できる。性能・費用の改善は AWS の説明であり、独立した測定結果は確認していない。日本語版の公開日は 11 月 18 日、英語版は 11 月 13 日と表示される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- AWS 日本語公式ブログ、AWS 英語版公式ブログ、AWS for SAP MCP Server ユーザーガイド。詳細な認証設定は記事から案内される SSO 設定記事を参照。

## 変更履歴

- 2026-12-23: 初回登録
