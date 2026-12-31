---
name: "PlayJev"
genre: "coding-agent"
url: "https://github.com/filedcom/playjev"
repo: "filedcom/playjev"
license: "MIT"
stars: 25
language: "TypeScript"
created: "2026-09-20"
updated: "2026-12-20"
forks: 3
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 491
archived: false
flags: ["unverified"]
risk_notes: "READMEはEvals節の途中で切れており、末尾の仕様は確認できない。プロジェクトはexperimentalで、README自身が本番安定版ではないと説明している。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138266638034018400"]
fetched_at: "2026-12-31T12:29:26.812280+00:00"
---

# PlayJev

## 出来ること

- 既存のPlaywrightページを自然言語で操作し、クリック、ページ遷移、フォーム入力、ページ状態の確認や選択を行うTypeScriptライブラリ。`act()`は対象を採点して操作を選び、Playwright経由で実行後に結果を検証する。`check()`、`choose()`、`rate()`も提供する。READMEでは、Jevがブラウザ上の判断を行い、Playwrightが操作を実行すると説明している。

## 目的・背景

- PlaywrightのAPIを維持しながら、自然言語によるブラウザ操作と判断を組み合わせる。READMEは、Jevが固定された操作語彙から判断し、セレクターや任意のJavaScriptを生成しない設計として説明している。

## 依存関係

- READMEに明記された要件はNode.js 20以上、Chromium/CDP、TypeSafe Jev APIへのアクセス。導入例は`@filed/playjev`、`playwright`のインストールと`npx playwright install chromium`。

## 実行条件

- TypeSafe Jev API keyが必要。READMEはTypeSafe consoleでアクセスを取得するよう案内している。Node.js 20以上とChromium/CDPが必要で、プロジェクトはexperimentalと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install @filed/playjev playwright`を実行し、`npx playwright install chromium`でChromiumを導入する。`TYPESAFE_API_KEY`を設定してから、`chromium.launch()`でブラウザーを起動し、`playjev(await browser.newPage())`でページをラップする。ページへ移動した後、`page.act("Open the documentation link")`などで操作し、`page.check(...)`で状態を確認する。

## 変更履歴

- 2026-12-31: 初回登録
