---
name: "i-am-not-a-robot"
genre: "mcp-server"
url: "https://github.com/mcpware/i-am-not-a-robot"
repo: "mcpware/i-am-not-a-robot"
license: "MIT"
stars: 3
language: "JavaScript"
created: "2026-06-15"
updated: "2026-11-21"
forks: 1
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 73
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/awe0_io/status/2130231600172642335"]
fetched_at: "2027-01-02T05:47:58.111537+00:00"
---

# i-am-not-a-robot

## 出来ること

- MCPサーバーとして、ブラウザー上のCAPTCHAを人間のスマートフォンへ中継し、タップ入力をCDP経由で元のブラウザーへ送り返す。READMEはreCAPTCHA v2/v3/Enterprise、hCaptcha、Cloudflare Turnstileの検出と通過判定に対応すると説明している。画像チャレンジの自動解答機能ではなく、人間が解く設計。

## 目的・背景

- ブラウザー自動化エージェントがCAPTCHAに遭遇した際、作業を止めずに人間へ引き継ぐための仕組み。READMEでは、利用者が端末から離れている状況を想定し、公開URL経由でスマートフォンにチャレンジを表示すると説明している。利用は許可された自動化、自分のアカウントやタスク向けとしている。

## 依存関係

- README記載の実行時依存は`ws`と`@modelcontextprotocol/sdk`。公開トンネルの既定経路ではcloudflaredを一度自動取得してキャッシュし、利用できない場合はlocalhost.run、次にpinggyを使うと記載。独自ホストを指定してトンネルを省略する方法も記載されている。

## 実行条件

- Node.js 18以上。エージェント側ブラウザーにCDP接続できることが必要で、Playwright、Puppeteer、browser-useなどCDPを公開するブラウザーを利用できるとREADMEにある。CDP接続口のないスクリーンショット専用エージェントは対象外。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは`claude mcp add i-am-not-a-robot -- npx -y i-am-not-a-robot`で追加する。他のMCPクライアントでは、コマンド`npx`、引数`[-y, i-am-not-a-robot]`をMCPサーバー設定に指定する。CAPTCHA発生時に`start_human_relay({ cdpUrl })`を呼んで返された`relayUrl`を人間へ渡し、その後`await_human_solve()`で通過を待つ。

## 変更履歴

- 2027-01-02: 初回登録
