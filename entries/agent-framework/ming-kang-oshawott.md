---
name: "Oshawott"
genre: "agent-framework"
url: "https://github.com/ming-kang/Oshawott"
repo: "ming-kang/Oshawott"
license: "MIT"
stars: 3
language: "TypeScript"
created: "2026-11-12"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 78
commit_cadence: "daily"
commits_90d: 100
size_kb: 7941
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は会話ごとに独立したファイル領域があると説明しているが、READMEは全会話が共用する10 GiBのワークスペースを説明している。 投稿では会話ごとに独立したファイル領域と説明されているが、READMEでは全会話が10 GiBの共有ワークスペースを使うと記載。ページ変更操作やページ内コード実行は確認を有効にでき、コード実行は毎回コードを表示して確認を待つ。実機での動作は未検証。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124035114074046702"]
fetched_at: "2026-12-26T10:16:13.836562+00:00"
---

# Oshawott

## 出来ること

- ChromiumとFirefox向けのPi DurableベースのブラウザーAgent拡張。会話・ツール呼び出し・タスク進行を保存し、ブラウザー再起動後に続行できるとREADMEに記載。ページ閲覧、内容抽出、要素操作、タブ管理に対応。ページ変更操作は確認設定を利用でき、ページ内コードの実行は実行前にコードを表示して確認を待つ。ファイル操作用のBashとJavaScript実行機能も記載されている。

## 目的・背景

- ブラウザー内でAgentの会話やタスクを継続し、ページ操作やファイル処理を行うための拡張。これらの機能説明はリポジトリREADMEに基づくもので、独立した実機検証結果ではない。

## 依存関係

- ビルドにはNode.js 26以上が必要。READMEの導入手順はnpm installの後にnpm run buildを実行する。

## 実行条件

- ビルド成果物はdist/chromiumとdist/firefox。Chromiumはchrome://extensionsで開発者モードを有効にしてdist/chromiumを読み込む。Firefoxはabout:debugging#/runtime/this-firefoxからdist/firefox/manifest.jsonを読み込む。READMEによると、この方法で読み込んだFirefox拡張は再起動後に無効になる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 26以上を用意し、リポジトリでnpm install、npm run buildを実行する。その後、Chromiumではchrome://extensionsからdist/chromiumを読み込み、Firefoxではabout:debugging#/runtime/this-firefoxからdist/firefox/manifest.jsonを読み込む。

## 変更履歴

- 2026-12-26: 初回登録
