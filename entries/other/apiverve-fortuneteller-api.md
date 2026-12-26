---
name: "Fortune Teller API"
genre: "other"
url: "https://github.com/apiverve/fortuneteller-api"
repo: "apiverve/fortuneteller-api"
license: "MIT"
stars: 57
language: "C#"
created: "2025-12-09"
updated: "2026-11-16"
forks: 8
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 33
size_kb: 211
archived: false
flags: ["unverified"]
risk_notes: "APIキーが必要です。料金、恒常的な無料枠、利用上限、カード要否は添付READMEから確認できません。READMEの「99.9% uptime SLA」「24 global regions」などは提供者の記載で、独立確認されていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/bkdgiffug/status/2132914589386031405"]
fetched_at: "2026-12-26T09:14:43.605827+00:00"
---

# Fortune Teller API

## 出来ること

- READMEによると、love、career、health、wealth、travelなどのカテゴリで占い結果を生成するAPIです。GETエンドポイントを呼び出し、fortune、insight、timeframe、categoryなどを含むレスポンスを受け取る例が掲載されています。

## 目的・背景

- アプリケーションへ占い機能を組み込むためのAPIとして紹介されています。Web・モバイルアプリ、自動化、SaaS、データ処理での利用例はREADME上の提供者による説明です。

## 依存関係

- READMEには複数言語向けSDKとインストールコマンドが掲載されています。各SDKの詳細な依存関係は添付READMEから確認できません。

## 実行条件

- APIリクエストにはヘッダーでAPIキーを渡す必要があります。料金、無料枠、利用上限、カード要否は不明です。

対応言語: SDKはJavaScript/Node.js、C#/.NET、Python、Ruby、PHP、Dart、Android、Go向けと記載。APIの自然言語入出力対応範囲は不明。（出典: https://github.com/apiverve/fortuneteller-api）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、APIキーを取得して `https://api.apiverve.com/v1/fortuneteller` にGETリクエストを送ります。例では `category` と `question` をクエリに指定し、レスポンスの `status` を確認して `data` を読み取ります。JavaScriptとcURLの例が掲載されています。

## 変更履歴

- 2026-12-26: 初回登録
