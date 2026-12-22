---
name: "USend"
genre: "link-service"
url: "https://github.com/frankfika/usend"
repo: "frankfika/usend"
license: "MIT"
stars: 21
language: "JavaScript"
created: "2026-08-01"
updated: "2026-11-12"
forks: 2
open_issues: 5
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 7469
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ruyi3699/status/2122376903252402488"]
fetched_at: "2026-12-22T05:49:13.392756+00:00"
---

# USend

## 出来ること

- 公式READMEによると、USendはブラウザーで使う一時転送ツールです。最大20 MBの単一ファイルまたは最大12,000字のテキストを、8桁の使い捨てペアリングコードで別の端末へ送れます。READMEはECDH P-256、HKDF-SHA-256、AES-256-GCMを使った端末間暗号化を説明しています。転送データは受信完了、送信者による取消し、または設定した期限で削除されるとしています。これらの機能・安全性はプロジェクトの説明に基づき、独立した実機検証ではありません。

## 目的・背景

- アカウント登録や長期共有リンクを使わずに、端末間でファイルやテキストを一時転送することを目的としています。

## 依存関係

- ローカル実行にはNode.js 20以上が必要です。READMEはReact 19とCloudflare Workersを掲げ、CloudflareのDurable Objectsを転送ルームやペアリングコード管理に使う構成を説明しています。

## 実行条件

- オンライン利用はREADME記載の https://usend.xyz/ にアクセスします。ローカル実行ではNode.js 20以上を用います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- オンラインでは、送信端末でファイルまたはテキストを選び、必要に応じて安全コード確認・同一ネットワーク制限・受信パスワードを設定します。ペアリングコードを生成して受信端末に入力し、既定では両端末の安全コードを照合してから送信します。ローカルでは `git clone https://github.com/frankfika/usend.git`、`cd usend`、`npm install`、`npm run dev` の順に実行します。Cloudflareのローカル実行環境を使う場合は `npm run dev:edge` を実行します。

## 変更履歴

- 2026-12-22: 初回登録
