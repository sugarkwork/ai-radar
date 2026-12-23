---
name: "Shopify Builds"
genre: "coding-agent"
url: "https://github.com/domocarroll/shopify-builds"
flags: ["unverified"]
risk_notes: "作者は実クライアント案件で未検証と記載している。実用性・再現性は未確認。READMEはShopify 2025–2026年の調査に基づくとするが、個々の記載の正確性はこの資料だけでは独立確認していない。 GitHub APIでライセンスを確認できていません。"
repo: "domocarroll/shopify-builds"
stars: 5
forks: 1
open_issues: 0
size_kb: 79
language: "unknown"
created: "2026-02-20"
updated: "2026-02-20"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Venomz0_/status/2134051389496344990"]
fetched_at: "2026-12-23T03:58:40.379516+00:00"
---

# Shopify Builds

## 出来ること

- READMEによると、Claude Codeのskills、agents、MCP設定を組み合わせ、Shopifyのテーマ、headless storefront、アプリ、checkout customizationなどの開発作業を支援する構成。12個のskillsと6個の専門agentsを掲げている。これは作者の機能説明であり、実案件での成果を示すものではない。

## 目的・背景

- 作者は、Shopify開発がLiquid、GraphQL Admin API、Hydrogen、Shopify Functions、checkout extensibilityなど複数領域にまたがるため、知識・制約・パターンをClaude Codeから利用できる形にまとめたと説明している。

## 依存関係

- README記載の前提はClaude Code、Shopify CLI、Shopify Partner accountとdevelopment storeへのアクセス。テーマ向けのshopify-liquid-mcp、ストア操作向けの@ajackus/shopify-mcp-serverなど、用途に応じたMCPサーバー設定も記載されている。

## 実行条件

- README記載では、Shopify CLIを `npm install -g @shopify/cli@latest` でインストールし、リポジトリをcloneした後にClaude CodeのMCP設定を追加して利用する。Shopify Partner accountとdevelopment storeへのアクセスが前提として挙げられている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのSetupに従い、`git clone https://github.com/domocarroll/shopify-builds.git`、`cd shopify-builds` を実行。必要なMCPサーバーを `claude mcp add` で設定し、プロジェクト内で `claude` を起動して `/shopify-discovery` などのskillを呼び出す。READMEは `@shopify/dev-mcp`、テーマ向け `shopify-liquid-mcp`、ストア操作向け `@ajackus/shopify-mcp-server` の設定例を掲載している。

## 変更履歴

- 2026-12-23: 初回登録
