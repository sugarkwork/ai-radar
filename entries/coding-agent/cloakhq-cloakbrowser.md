---
name: "CloakBrowser"
genre: "coding-agent"
url: "https://github.com/CloakHQ/CloakBrowser"
repo: "CloakHQ/CloakBrowser"
license: "MIT"
stars: 35591
language: "Python"
created: "2026-02-22"
updated: "2026-12-05"
forks: 3049
open_issues: 178
commits_30d: 32
commit_cadence: "daily"
commits_90d: 100
size_kb: 8087
archived: false
flags: ["unverified"]
risk_notes: "検出サイトを通過するという効果はREADMEおよび投稿者の主張で、独立検証は未確認。起動ごとにライセンスキーが必要で、無料キーの取得にはメールが必要とREADMEに記載。 .NETクライアントはコミュニティ保守とされており、公式ラッパーと同等の保守状況は確認できない。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/QQTeng/status/2129535779798204856"]
fetched_at: "2026-12-07T09:34:04.803785+00:00"
---

# CloakBrowser

## 出来ること

- 公式READMEによると、ChromiumのC++ソースに指紋関連のパッチを適用し、PythonおよびJavaScriptからPlaywright互換のAPIで起動できます。Puppeteer向けの読み込み方法も記載されています。マウス・キーボード・スクロールの操作を人間らしくする`humanize=True`、プロキシ、タイムゾーン・ロケール設定なども紹介されています。検出サイトでの通過実績や効果はREADMEと投稿者の主張であり、独立した確認はありません。

## 目的・背景

- 投稿者は、対象サイトのボット検証に対処する用途として紹介し、ChromiumのC++コードを変更してブラウザー指紋を調整すると説明しています。これは投稿者の説明です。READMEもソースレベルの指紋パッチを掲げていますが、検出回避の成否はサイトや環境によって変わり得ます。

## 依存関係

- READMEにはPython版の`pip install cloakbrowser`、JavaScript版の`npm install cloakbrowser playwright-core`または`puppeteer-core`、任意のGeoIP機能向け`cloakbrowser[geoip]`が記載されています。初回実行時に対象プラットフォーム向けChromiumバイナリを自動ダウンロードするとしています。

## 実行条件

- JavaScript/Node.js版はNode.js 22.12以上と記載されています。初回実行時に約200MBのブラウザーバイナリを取得し、各起動にライセンスキーが必要です。READMEは無料キーの取得にメールが必要と説明しています。Windows、Linux、macOSの対応ビルドをREADMEに列挙しています。

対応言語: PythonとJavaScriptのラッパーをREADMEに記載。Puppeteer向けJavaScript経路もあり、.NET/C#クライアントについてはコミュニティ保守と説明。自然言語の入力・出力対応言語は確認できない。（出典: https://github.com/CloakHQ/CloakBrowser）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonでは`pip install cloakbrowser`後、`from cloakbrowser import launch`、`browser = launch()`で起動し、`browser.new_page()`と`page.goto("https://example.com")`でページを開く例がREADMEにあります。初回起動時はライセンスキーを求められます。JavaScript/Node.js版のインストール例にはNode.js 22.12以上が必要です。

## 変更履歴

- 2026-12-07: 初回登録
