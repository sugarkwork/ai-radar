---
name: "agy-family"
genre: "other"
url: "https://github.com/xy-tuoren/agy-family"
repo: "xy-tuoren/agy-family"
license: "MIT"
stars: 232
language: "JavaScript"
created: "2026-11-29"
updated: "2026-12-25"
forks: 46
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5736
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/fhwofjow51260/status/2132452185745363259"]
fetched_at: "2026-12-26T17:07:05.070689+00:00"
---

# agy-family

## 出来ること

- READMEによると、Antigravityの家庭グループでメンバー別の用量を集計して看板に表示し、超過時の通知や自動ロックを設定できます。READMEは、クライアントが時間・モデル・Token・参考金額の統計を送信し、チャット内容・コード・認証情報は送信しないと説明しています。これらはリポジトリ作者の説明で、独立した動作確認はしていません。

## 目的・背景

- 作者は、家庭グループで共有されるAntigravityの用量について、公式表示ではメンバーごとの使用量が分からない問題を解決する目的だと説明しています。

## 依存関係

- READMEは依存関係なしと記載しています。Cloudflare Workers + D1、またはDocker / Node.js SQLiteでの運用手順を掲載しています。

## 実行条件

- READMEのバッジとクイックスタートにはNode.js 22.13以上とあります。クライアントの利用対象としてAntigravity 2.0デスクトップ版、IDE、agy CLI等が挙げられています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 管理者は `npm i -g agy-family` の後に `agy-family deploy` を実行してCloudflareへデプロイできます。メンバーは `npm i -g agy-family` の後、管理者から受け取った招待URLを使って `agy-family join "agyfam://join?d=..."` を実行します。Docker / VPS向けの手順もREADMEにあります。

## 変更履歴

- 2026-12-26: 初回登録
