---
name: "Stock SDK"
genre: "finance-quant"
url: "https://github.com/chengzuopeng/stock-sdk"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿のPine Script製TradingView指標群という説明に対し、READMEはTypeScript製金融データSDKとしている。 元投稿はCHRD Indicator Suite、Pine Script、MITを説明しており、添付READMEのStock SDKとは名称・実装・機能が異なる。投稿の底部検出器や0DTE専用指標の説明は採用しない。ライセンスは取得済みメタデータではISC。"
repo: "chengzuopeng/stock-sdk"
stars: 2063
forks: 212
open_issues: 0
size_kb: 3935
language: "TypeScript"
created: "2025-12-12"
updated: "2026-12-22"
archived: false
license: "ISC"
commits_30d: 35
commits_90d: 58
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/_zheergen/status/2135252773566607635"]
fetched_at: "2026-12-23T22:33:14.091242+00:00"
---

# Stock SDK

## 出来ること

- READMEによると、A株・香港株・米国株などの相場やローソク足を取得できる。MA、MACD、RSIなどの指標、シグナル検出、条件による銘柄選別、ローカルバックテストを提供する。CLIとMCPサーバーも含む。

## 目的・背景

- ブラウザーとNode.jsの金融データ処理を共通のTypeScript APIで扱う。Node版は複数データ源の切り替えや財務・ニュース関連のAPIを備えると作者は説明している。バックテストの収益性は確認されていない。

## 依存関係

- READMEではstock-sdkは依存なし、stock-node-sdkはundiciのみと説明されている。

## 実行条件

- stock-sdkはブラウザーまたはNode.js 18以降、stock-node-sdkはNode.js 18.17以降。Node版のインストール例はBeta版を指定している。v1からv2への移行には破壊的変更がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの基本版の手順は `npm install stock-sdk`。TypeScriptで `import { StockSDK } from 'stock-sdk';` と `const sdk = new StockSDK();` を記述し、`await sdk.quotes.cnSimple(['sh000001'])` で相場を取得する例がある。CLIの例は `npx stock-sdk quote 600519 00700 AAPL`。

## 変更履歴

- 2026-12-23: 初回登録
