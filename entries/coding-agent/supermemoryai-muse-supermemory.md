---
name: "muse-supermemory"
genre: "coding-agent"
url: "https://github.com/supermemoryai/muse-supermemory"
repo: "supermemoryai/muse-supermemory"
license: "MIT"
stars: 3
language: "JavaScript"
created: "2026-09-17"
updated: "2026-12-09"
forks: 1
open_issues: 8
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 77
archived: false
flags: ["unverified"]
risk_notes: "Supermemoryの利用料金・利用上限・データ保持条件は添付READMEでは確認できません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138832622214103122"]
fetched_at: "2027-01-01T12:46:53.732955+00:00"
---

# muse-supermemory

## 出来ること

- Muse Codeのセッション開始時にプロジェクト情報と最近の記憶を注入し、実質的なプロンプトごとにSupermemoryを検索、セッション終了時に会話内容を保存します。必要に応じてメモリの検索・保存・一覧表示を行うMCPツールも提供します。

## 目的・背景

- Muse Codeで作業した内容をセッションやプロジェクトをまたいで保持するためのプラグインです。

## 依存関係

- Supermemoryサービスを利用します。Node.js 18以上がPATH上に必要で、認証には初回のブラウザログイン（OAuth with PKCE）または保存済みAPIキーを使う方法がREADMEに記載されています。

## 実行条件

- Muse Code 1.3以上でプラグインを有効にして使用します。READMEにはCLIからマーケットプレイスを追加してインストール・承認する手順と、リポジトリをローカルバンドルとしてインストールする手順があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Muse Codeのセッション内で`/plugins`を開いて導入します。CLIの場合は`MUSE_EXPERIMENTAL_PLUGINS=1`を設定し、`muse plugins marketplace add supermemory https://github.com/supermemoryai/muse-supermemory`、`muse plugins install supermemory@supermemory`、`muse plugins approve supermemory`を実行します。初回セッションでブラウザ認証を行います。

## 変更履歴

- 2027-01-01: 初回登録
