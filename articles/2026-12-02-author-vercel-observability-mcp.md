---
name: "Vercel ObservabilityでMCPサーバーを監視する"
genre: "mcp-server"
url: "https://vercel.com/changelog/monitor-mcp-servers-in-vercel-observability"
published: "2026-12-02"
flags: []
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/CaseyGowrie/status/2129956515490709831"]
fetched_at: "2027-01-02T09:57:52.417603+00:00"
---

# Vercel ObservabilityでMCPサーバーを監視する

## テーマ

- Vercel ObservabilityでMCPサーバーのツール呼び出し量、失敗理由、P50/P75/P95レイテンシ、クライアント利用状況を確認する方法。

## 著者の主張

- Vercelの説明では、MCP監視はpublic betaとしてHobby、Pro、Enterpriseで利用可能。標準のOpenTelemetry MCP SERVERスパンを読み取り、Vercel固有属性は不要。Vercel Functionsではmcp-handler 2.4.0以降に対応するとしている。記事はinstrumentation.tsでregisterMcpOTel()を登録する例、MCPルートのサンプリング設定、vercel metricsによる集計、vercel traces searchによる個別スパン検索を示す。Vercelは自身のMCPでこの機能を使い、1日数百万回のツール呼び出しを処理していると述べる。

## 裏取り・注意点

- 設定例と機能説明はVercel公式記事に記載された内容。これは公式資料に手順が掲載されていることの確認であり、独立した実機検証ではない。記事によればMCPスパンは通常のVercel Tracingスパンとして課金され、別アドオンやObservability Plusは不要。トレース保持期間はHobbyで3日、ProおよびEnterpriseで14日と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel公式Changelog「Monitor MCP servers in Vercel Observability」: https://vercel.com/changelog/monitor-mcp-servers-in-vercel-observability

## 変更履歴

- 2027-01-02: 初回登録
