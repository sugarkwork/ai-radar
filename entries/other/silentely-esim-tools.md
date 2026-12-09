---
name: "eSIM Tools"
genre: "other"
url: "https://github.com/Silentely/eSIM-Tools"
repo: "Silentely/eSIM-Tools"
license: "MIT"
stars: 2248
language: "JavaScript"
created: "2025-08-01"
updated: "2026-12-06"
forks: 245
open_issues: 1
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 48
size_kb: 26546
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・対応条件は作者の説明。実用性や再現性、アカウント認証情報の扱いを独立検証していない。READMEはローカル実行にNode.js 18以上、pnpm 10以上、対応ブラウザを要求する一方、README上部にはオンライン利用も案内されている。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/bkdgiffug/status/2121054942257422558"]
fetched_at: "2026-12-09T06:35:18.000870+00:00"
---

# eSIM Tools

## 出来ること

- 作者は、既存のGiffgaffまたはSimyo契約者向けに、物理SIMからeSIMへの切替、端末変更時のeSIM移行、QRコードとLPA文字列の生成に対応すると説明している。GiffgaffはSMS認証による有効化、または公式アプリで£10を支払済みの場合のeSIM取得、Simyoはアカウントログイン後の端末変更または既存eSIM取得という手順をREADMEに掲載。新規番号の登録は対象外とされる。これらはREADME上の説明で、独立した動作確認ではない。

## 目的・背景

- 投稿者は、GiffgaffやSimyoの物理SIMからeSIMへ切り替える際の手間を課題として挙げ、このツールが手順を可視化すると紹介している。READMEも既存契約者のeSIM切替・移行用途を掲げている。

## 依存関係

- ローカル実行ではpnpmによる依存関係のインストールをREADMEが案内している。具体的な依存パッケージはこのREADME抜粋では確認できない。

## 実行条件

- README記載のローカル実行要件はNode.js 18.0.0以上、pnpm 10.0.0以上、Chrome 90以降・Firefox 85以降・Safari 14以降・Edge 90以降のモダンブラウザ。オンライン利用も案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのローカル起動手順: `git clone https://github.com/Silentely/eSIM-Tools.git`、`cd eSIM-Tools`、`pnpm install`、`cp env.example .env`して必要な設定を記入し、`pnpm run dev`を実行する。利用者向けには、GiffgaffはOAuth 2.0 PKCEまたはCookieでログインし、メール/SMSの認証コードを入力して有効化またはeSIM取得を選ぶ。Simyoはオランダの電話番号とパスワードでログインし、端末変更または既存eSIM取得を選び、メール/SMSの認証コードを入力してQRコードを読み取る。

## 変更履歴

- 2026-12-09: 初回登録
