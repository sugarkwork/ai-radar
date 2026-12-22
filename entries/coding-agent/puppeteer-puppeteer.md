---
name: "Puppeteer"
genre: "coding-agent"
url: "https://github.com/puppeteer/puppeteer"
repo: "puppeteer/puppeteer"
license: "Apache-2.0"
stars: 95982
language: "TypeScript"
created: "2017-05-09"
updated: "2026-12-21"
forks: 9584
open_issues: 189
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1667527
archived: false
flags: ["unverified"]
risk_notes: "ブラウザーのインストールスクリプトがパッケージマネージャーによりブロックされる場合、実行時エラーが起こりうる。READMEは手動インストール手順を案内している。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xwhrrari/status/2121951458958377275"]
fetched_at: "2026-12-21T11:32:00.975391+00:00"
---

# Puppeteer

## 出来ること

- ChromeまたはFirefoxを制御する。READMEの例ではページ遷移、画面サイズ変更、キーボード操作、入力、クリック、要素のテキスト取得を行う。既定ではヘッドレスで動作する。

## 目的・背景

- DevTools ProtocolまたはWebDriver BiDiを高水準APIから利用するためのライブラリ。READMEはブラウザー自動化・デバッグ向けのPuppeteerベースのMCPサーバーとしてchrome-devtools-mcpを紹介している。

## 依存関係

- puppeteerまたはpuppeteer-coreをインストールする。puppeteerはインストール時に互換Chromeを取得する。puppeteer-coreはChromeを自動取得しない。

## 実行条件

- READMEの操作例はTypeScript構文を使用する。ブラウザー取得がブロックされた場合は手動で必要なブラウザーをインストールする。OSやランタイムの最低バージョンは添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm i puppeteer` を実行する。
2. ブラウザー取得がブロックされた場合は `npx puppeteer browsers install` を実行する。
3. `import puppeteer from 'puppeteer';` で読み込み、`await puppeteer.launch()`、`await browser.newPage()` の順に呼び出す。
4. `await page.goto('https://developer.chrome.com/')` で移動し、操作後に `await browser.close()` で終了する。

## 変更履歴

- 2026-12-22: 初回登録
