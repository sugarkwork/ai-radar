---
name: "AnyCrawl"
genre: "other"
url: "https://github.com/any4ai/AnyCrawl"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。対応自然言語とOSの対応範囲は添付READMEでは不明。"
repo: "any4ai/AnyCrawl"
stars: 3651
forks: 379
open_issues: 6
size_kb: 12659
language: "TypeScript"
created: "2025-03-31"
updated: "2026-12-16"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 19
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Chenfacai0/status/2134003010493620585"]
fetched_at: "2026-12-23T09:56:06.004266+00:00"
---

# AnyCrawl

## 出来ること

- READMEによれば、単一ページの抽出、サイト巡回、複数検索エンジンのSERP取得、バッチ処理、LLMによるJSON抽出に対応する。ブラウザー利用時の性能は未測定。

## 目的・背景

- Webコンテンツを収集し、LLM向けの構造化データに変換するためのツールキット。静的HTMLにはcheerio、JavaScript描画にはplaywrightまたはpuppeteerを指定する。

## 依存関係

- Node.js、TypeScriptを使用。READMEはRedisを掲示しているが、必須条件かは添付範囲では不明。ブラウザー実行時にはCloakBrowserを使用すると説明されている。

## 実行条件

- CloakBrowserにはNode.js 20以上が必要。ローカル配置では書き込み可能なCLOAKBROWSER_CACHE_DIRを設定できる。GeoIP自動解決は初回に約70 MBのデータを取得するとREADMEに記載。固定地域ではANYCRAWL_BROWSER_TIMEZONEとANYCRAWL_BROWSER_LOCALEを指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- APIキーを用意し、POST https://api.anycrawl.dev/v1/scrape にContent-Type: application/jsonとBearer認証ヘッダーを付け、本文 {"url":"https://example.com","engine":"cheerio"} を送る。セルフホストの場合はAPIのホストを自分のサーバーに置き換える。認証を有効にしたセルフホストではキー生成が必要。添付READMEのキー生成コマンドは伏せ字のため省略。

## 変更履歴

- 2026-12-23: 初回登録
