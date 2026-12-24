---
name: "Browserless"
genre: "agent-framework"
url: "https://github.com/browserless/browserless"
repo: "browserless/browserless"
license: "unknown"
stars: 14055
language: "TypeScript"
created: "2017-11-17"
updated: "2026-12-24"
forks: 1067
open_issues: 23
commits_30d: 67
commit_cadence: "daily"
commits_90d: 100
size_kb: 106338
archived: false
flags: ["unverified"]
risk_notes: "提供されたREADME本文ではライセンス条件を確認できず、licenseはunknown。利用前に公式リポジトリのライセンス条件を確認すること。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/stretchcloud/status/2135795824248721840"]
fetched_at: "2026-12-24T08:44:52.092452+00:00"
---

# Browserless

## 出来ること

- READMEでは、Browserless上の実ブラウザーをPuppeteerまたはPlaywrightから操作する方法を掲載している。HTTP/WebSocket経由のBrowserQL操作や、ChromiumをJSONコマンドで操作するAgent WebSocketも説明されている。READMEによると、Agent WebSocketはgoto、snapshot、click、type、screenshotなどに対応する。

## 目的・背景

- READMEは、AIエージェントや自動化向けに、クラウドまたは利用者のサーバー上でブラウザーを動かすサービスとして説明している。

## 依存関係

- READMEの例ではDockerイメージを起動し、クライアント側でPuppeteerまたはPlaywrightを使う。Agent WebSocketの例はNode.js 22以降の組み込みWebSocketクライアントを使用する。

## 実行条件

- READMEのAgent WebSocket例はBrowserless Chromium v2.67.0以降を指定している。接続ごとの既定タイムアウトは30秒と記載され、エージェントセッションではTIMEOUTを延長する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、TOKENを設定して `docker run -d -p 127.0.0.1:3000:3000 -e TOKEN ghcr.io/browserless/chromium` で起動し、同じトークンを使ってPuppeteerまたはPlaywrightから `ws://localhost:3000` に接続する。トークン未設定では複数のルートが既定で未認証になるとの注意も記載されている。

## 変更履歴

- 2026-12-24: 初回登録
