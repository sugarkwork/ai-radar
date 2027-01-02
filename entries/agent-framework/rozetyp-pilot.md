---
name: "Pilot"
genre: "agent-framework"
url: "https://github.com/rozetyp/pilot"
repo: "rozetyp/pilot"
stars: 3
forks: 1
open_issues: 1
size_kb: 498
language: "HTML"
created: "2026-03-30"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 9
commits_90d: 10
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/awe0_io/status/2130231600172642335"]
fetched_at: "2027-01-02T05:48:17.709873+00:00"
---

# Pilot

## 出来ること

- 既存のブラウザーへCDPで接続し、人がライブ画面を操作してログイン、2FA、CAPTCHAなどの問題に対応する。対応例としてPuppeteer、Playwright、Browser Use、MCPクライアントをREADMEに記載。人が完了すると、エージェントは同じブラウザーとページ状態で処理を続ける。

## 目的・背景

- ブラウザーエージェントだけでは処理しにくい認証やCAPTCHAなどの場面で、人に引き継ぐための仕組み。READMEでは、認証情報やコードをモデルのプロンプトに渡さず、自分のサーバー経由でチームの人へリンクを送る設計と説明している。

## 依存関係

- READMEのデモにはNode.js 20以上とGoogle Chromeが必要。Playwright例ではPlaywrightとChromiumの追加インストールが必要。Browser Use連携例ではbrowser-useとhttpxが必要。

## 実行条件

- Pilotサーバーが対象ブラウザーのCDPアドレスへ接続できること。ローカルChromeではサーバーを同じマシンで実行する例、クラウドブラウザーではプロバイダーのwss:// URLを使う例がREADMEにある。ブラウザーのデバッグポートは同じコンピューター上のプログラムから操作可能になるとREADMEが注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のデモ手順: `git clone https://github.com/rozetyp/pilot && cd pilot`、`npm install`、`npm run demo`。起動後に表示される救援リンクを開いてページを操作し、Doneを押すと、スクリプトがページ状態を確認する。

## 変更履歴

- 2027-01-02: 初回登録
