---
name: "cf-workers-nav"
genre: "link-service"
url: "https://github.com/lineagett/cf-workers-nav"
repo: "lineagett/cf-workers-nav"
license: "unknown"
stars: 417
language: "JavaScript"
created: "2025-05-25"
updated: "2026-12-19"
forks: 212
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 668
archived: false
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載を確認できず、利用・再配布条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2123308039293788169"]
fetched_at: "2026-12-24T21:34:22.126986+00:00"
---

# cf-workers-nav

## 出来ること

- Cloudflare Workers上で動作する個人用ナビゲーションページ。リンクの追加・編集・削除、Chrome／EdgeのHTMLブックマーク取り込み、JSONのインポート・エクスポートと自動バックアップに対応するとREADMEに記載。アイコン取得、ドラッグ並べ替え、ログイン後のみ表示するプライベートリンク、検索、テーマ変更、ダークモード、カード／アプリ表示も説明されている。

## 目的・背景

- よく使うサイトを整理する個人用ナビゲーションページを、Cloudflare Workers上に軽量に構築するプロジェクト。

## 依存関係

- READMEではCloudflare Workers上で実行し、Cloudflare KVにデータを保存すると説明。KV名前空間CARD_ORDERの作成とWorkerへのバインドが必要。

## 実行条件

- READMEの手順ではCloudflareでWorkerを作成してworkers.jsを配置し、CARD_ORDERというKV名前空間を作成・バインドする。ADMIN_PASSWORD（8文字以上）とJWT_SECRET（32文字以上を推奨）の設定が必須とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：CloudflareでWorkerを作成し、リポジトリのworkers.jsを貼り付けてデプロイする。CARD_ORDERというKV名前空間を作成してWorkerにバインドし、ADMIN_PASSWORDとJWT_SECRETを設定して再デプロイする。必要に応じてworkers.devサブドメインまたはカスタムドメインを設定する。

## 変更履歴

- 2026-12-24: 初回登録
