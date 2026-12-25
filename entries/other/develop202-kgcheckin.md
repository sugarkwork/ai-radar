---
name: "kgcheckin"
genre: "other"
url: "https://github.com/develop202/kgcheckin"
flags: ["unverified"]
risk_notes: "作者は毎日合計2日分のVIP取得を説明しているが、現在の付与条件や継続性は不明。READMEでは学習・技術研究用途に限定し、商用・違法利用を禁じている。ログイン情報とトークンを扱うため、フォーク先の権限管理に注意。正式なライセンス名は不明。 GitHub APIでライセンスを確認できていません。"
repo: "develop202/kgcheckin"
stars: 433
forks: 1475
open_issues: 5
size_kb: 1107
language: "JavaScript"
created: "2025-04-12"
updated: "2026-12-09"
archived: false
license: "unknown"
commits_30d: 2
commits_90d: 4
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/bkdgiffug/status/2123599710904520919"]
fetched_at: "2026-12-25T09:07:24.181971+00:00"
---

# kgcheckin

## 出来ること

- 作者によると、GitHub Actionsで酷狗概念VIPの签到を自動化する。QRコードまたは電話番号でログインでき、実行結果の通知先も設定できる。

## 目的・背景

- 毎日の手動签到を省くための仕組み。READMEでは酷狗APIのソースをMakcRe/KuGouMusicApiから利用したと説明している。

## 依存関係

- GitHub Actionsと酷狗アカウントを使用する。推奨のQRログインでは酷狗音楽アプリが必要。通知サービスは任意。

## 実行条件

- フォーク先にGitHubのfine-grained PATを設定する。対象リポジトリを限定し、Metadataは読み取り、Secretsは読み書きに設定する。PATをSecretに保存する。作者の説明では定期签到は北京時間01:10に実行される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをフォークする。2. PATを作成し、フォーク先のSecret `PAT` に保存する。3. Actionsの「二维码登录」でアプリからQRコードを読み取るか、「手机号登录」で `PHONE` と `CODE` を設定してログインする。4. Actionsの「签到」と「仓库保活」を有効にする。

## 変更履歴

- 2026-12-25: 初回登録
