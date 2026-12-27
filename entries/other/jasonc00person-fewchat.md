---
name: "FewChat"
genre: "other"
url: "https://github.com/jasonc00person/fewchat"
flags: ["unverified"]
risk_notes: "README記載のCloudflare料金や利用条件は作者の説明であり、現行の公式料金・条件との照合は未実施。運用時の費用・制限は利用前に確認が必要。"
repo: "jasonc00person/fewchat"
stars: 414
forks: 91
open_issues: 8
size_kb: 2298
language: "TypeScript"
created: "2026-11-24"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 17
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Ryrenz/status/2131329405750247555"]
fetched_at: "2026-12-27T18:29:56.193124+00:00"
---

# FewChat

## 出来ること

- READMEによると、Instagramの投稿・リールへのキーワードコメント、ストーリー返信、DMキーワードなどをきっかけにDMを送る自動化を作成できる。ビジュアルフロー作成、受信箱、連絡先とタグ、指標表示、送信キューと再試行機能も記載されている。AI返信は任意のベータ機能で、既定では無効と説明されている。これらは作者の機能説明で、独立した動作確認はしていない。

## 目的・背景

- Instagram向けDM自動化サービスのセルフホスト代替として、利用者自身のCloudflareアカウントで動かし、連絡先や会話を自身のデータベースに保存することを目的としているとREADMEに記載。作者は本体を無料・オープンソースと説明する一方、実運用にはCloudflare Workers Paidが必要としている。

## 依存関係

- README記載の前提は、InstagramのBusinessまたはCreatorアカウント、Facebookアカウント、InstagramにリンクしたFacebookページ、Cloudflareアカウント、Node.js 22以降。Instagram連携にはMeta上で自身のアプリを登録する手順が含まれる。

## 実行条件

- READMEではMac、Windows、Linux上での利用を案内し、Cloudflare上で稼働させる構成としている。セットアップ時にCloudflare認証やMeta側の設定を行う。作者の説明では実運用にWorkers Paid（月額5米ドル）が必要。料金・プラン条件は現行情報との照合をしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: 1) `git clone https://github.com/jasonc00person/fewchat.git` を実行して `cd fewchat`。2) `npm run setup` を実行し、質問に回答してCloudflareの認証を許可する。3) 作成された `MY-SETUP.md` に沿ってMeta側の設定を行い、FewChatのコンソールでInstagramにログインする。4) `npm run check` でセットアップ状態を確認する。最初の自動化はコンソールでAutomation → New Automationからテンプレートまたはトリガーを選び、DMを設定してTest、Publishする手順が記載されている。

## 変更履歴

- 2026-12-27: 初回登録
