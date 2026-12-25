---
name: "API Anything"
genre: "mcp-server"
url: "https://github.com/goodnight000/api-anything"
flags: ["unverified"]
risk_notes: "READMEによると、同梱サイトの一部の操作にはブラウザーまたはサインインが必要。掲載された機能や例の実機での再現性は独立確認していない。"
repo: "goodnight000/api-anything"
stars: 4687
forks: 615
open_issues: 7
size_kb: 20044
language: "TypeScript"
created: "2026-09-27"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2136349124417188139"]
fetched_at: "2026-12-25T11:25:05.979986+00:00"
---

# API Anything

## 出来ること

- 公式READMEは、Webサイト自身がデータ取得に使うリクエストを学習し、エージェント、ターミナル、コードから呼び出してJSONを得るツールと説明している。Google Maps、Flights、YouTube、Xなどの同梱サイト例を掲載。新しいサイトの学習ではChromiumブラウザーを使うと記載されている。

## 目的・背景

- READMEでは、ページ全体を取得しても必要なデータが含まれない場合があり、ページが送るリクエストのうちデータを返すものを見つけて再利用する方式を紹介している。繰り返す読み取り操作を対象にしたツールとして説明されている。

## 依存関係

- READMEの最短CLI例ではNode.js 22.13以上が必要。新しいサイトの学習にはローカルのChromiumブラウザーを使うと記載されている。

## 実行条件

- README記載のCLI例は npx -y api-anything call にURLと取得フィールドを渡して実行する。READMEによると通常はブラウザー、アカウント、APIキーなしで使えるが、一部の同梱操作にはブラウザーまたはサインインが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例：`npx -y api-anything call 'https://www.google.com/maps/search/ramen+in+vancouver' --fields name,rating,reviews`。新しいサイトを学習させる例として、ページURLの変数部分と学習用・確認用の値を `npx -y api-anything learn` に渡す手順も記載されている。

## 変更履歴

- 2026-12-25: 初回登録
