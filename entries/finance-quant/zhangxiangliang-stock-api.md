---
name: "stock-api"
genre: "finance-quant"
url: "https://github.com/zhangxiangliang/stock-api"
repo: "zhangxiangliang/stock-api"
flags: ["unverified"]
risk_notes: "第三者の公開行情接口をデータ源としており、READMEはデータの正確性・完全性・リアルタイム性・継続利用を保証しないと明記。商用・高頻度・本番利用では各データ源の規約、許諾、コンプライアンス確認が必要。独立した実機検証は未実施。"
stars: 2039
forks: 229
open_issues: 0
size_kb: 32935
language: "TypeScript"
created: "2020-07-21"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/_zheergen/status/2135903865342201888"]
fetched_at: "2026-12-24T10:28:40.175924+00:00"
---

# stock-api

## 出来ること

- READMEによると、A株・香港株・米国株の行情、複数銘柄の一括取得、K線、銘柄検索を扱うTypeScriptツール。Node.js API、ブラウザー、CLI、MCPに対応し、腾讯・新浪・东方财富のデータ源を自動選択または指定できる。MCPの内蔵ツールはget_stock、get_stocks、get_klines、search_stocks、inspect_stock。

## 目的・背景

- 株式行情データを取得するためのツールとしてREADMEで説明されている。データは第三者の公開行情接口に依存し、正確性・完全性・リアルタイム性・継続利用は保証されない。

## 依存関係

- READMEは実行時依存ゼロと説明している。Node.jsでの実行にはNode.js 18以上が必要。

## 実行条件

- Node.jsではnpm install stock-api後、TypeScriptからstocks.auto.getStockなどを呼び出す。ブラウザーではjsDelivrのIIFEビルドをscriptで読み込む方法を掲載。CLIはnpx stock-api、MCPはnpx -y stock-api mcpで起動する例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js: `npm install stock-api` の後、`import { stocks } from "stock-api";` とし、`await stocks.auto.getStock("SH510500")` などを実行する。コード例の銘柄コードはSH/SZ/HK/USの接頭辞形式。

## 変更履歴

- 2026-12-24: 初回登録
