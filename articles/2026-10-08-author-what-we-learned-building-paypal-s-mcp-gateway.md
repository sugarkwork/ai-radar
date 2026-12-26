---
name: "What We Learned Building PayPal's MCP Gateway"
genre: "article"
url: "https://developer.paypal.com/community/blog/PayPal_MCP_Gateway/"
published: "2026-10-08"
flags: ["unverified"]
risk_notes: "記事中のサーバー数・ツール呼び出し数・審査内容はPayPalチームの報告で、独立実測ではない。元投稿にあるKong、Gartner、Snowflakeの数値や主張はこの記事では確認できない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/stretchcloud/status/2136444347688390875"]
fetched_at: "2026-12-25T23:51:32.728401+00:00"
---

# What We Learned Building PayPal's MCP Gateway

## テーマ

- PayPalのMCP Gateway構築で得た、企業向けMCPの認証・認可、サーバーのオンボーディング、ツール発見、実行、監査に関する設計知見。

## 著者の主張

- PayPal Cosmos.AI Agentic Platform Teamは、リクエスト転送よりもidentity、authorization、onboardingに多くの作業を要したと説明する。記事では、呼び出し元のidentityをツール発見から認可、実行、監査まで保持し、実行直前にも認可を確認する設計を示す。サーバー登録では、Auth SDKによるIAMロール適用、登録、ソース・依存関係・配布経路のチェック、指摘のレビューを経て、承認済みツールをカタログに公開する手順を挙げている。ツールの説明文などのメタデータも検査対象とし、機微なサーバーには追加の手動レビューを行うという。大規模なツールカタログに対しては、権限範囲内を検索するtool_searchと、再認可して実行するexecute_toolの二段階方式を説明している。これらは記事の著者による設計説明・運用報告であり、ここで独立検証された性能や安全性の評価ではない。

## 裏取り・注意点

- 公式記事は2026-10-08公開と表示され、著者欄にはFaiz Mohammed、Amy Wang、Suraj Kumarと記載されている。記事自身の報告では、本番カタログは約200のアクティブなMCPサーバーと3,318の呼び出し可能ツールを含み、直近1か月の呼び出しは360万超。これらの数値や導入効果はPayPal側の報告であり、独立した測定結果として扱わない。元投稿に記載されたKong、Gartner、Snowflake関連の数値は対象記事の根拠に含まれない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- PayPal公式記事「What We Learned Building PayPal's MCP Gateway」: https://developer.paypal.com/community/blog/PayPal_MCP_Gateway/

## 変更履歴

- 2026-12-26: 初回登録
