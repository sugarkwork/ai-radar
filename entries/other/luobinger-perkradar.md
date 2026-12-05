---
name: "PerkRadar"
genre: "other"
url: "https://github.com/luobinger/PerkRadar"
repo: "luobinger/PerkRadar"
license: "MIT"
language: "TypeScript"
created: "2026-11-08"
updated: "2026-12-05"
archived: false
flags: ["unverified"]
risk_notes: "READMEによると取得元は固定の7件で、分類はタイトル規則による推定です。掲載項目の特典の実在性、期限、受取資格は検証されず、Epic以外の活動期限もアプリでは確認できません。原文および公式の活動案内で確認してください。"
stars: 558
forks: 128
open_issues: 0
size_kb: 15708
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/awe0_io/status/2120782725925966203"]
fetched_at: "2026-12-05T23:21:35.208452+00:00"
---

# PerkRadar

## 出来ること

- 固定された公開ソースから特典情報を取得し、タイトル・原文リンク・短い要約をSQLiteに保存してウェブ看板に表示します。タイトル検索、ソース・分類による絞り込み、並べ替え、保存、受取済みの印付けができます。外部通知はアプリ自体では送信しません。

## 目的・背景

- READMEでは、公開フィード等に散在する特典情報を集約する、自分で配置できるツールと説明されています。取得元は7件に固定され、呼び出し側から変更できません。

## 依存関係

- Docker実行にはDocker EngineとDocker Compose v2.24以降（またはDocker Desktop）が必要です。ソースを直接実行する場合はNode.js 22.13以降とnpmが必要です。Node組み込みの `node:sqlite` を使用し、依存関係は `package-lock.json` で固定されています。

## 実行条件

- 単一マシン上の単一インスタンスを想定し、常駐Nodeプロセスと書き込み可能なローカルSQLiteデータ領域が必要です。Dockerの場合は `git clone https://github.com/luobinger/PerkRadar.git`、`cd PerkRadar` の後、`docker compose -p perkradar up -d --build` で起動できます。コンテナのデータ領域はホストの `./data` に保存され、コンテナの `node` ユーザーが書き込める必要があります。公開する場合はTLSリバースプロキシと32文字以上のランダムな `PERKRADAR_ACCESS_TOKEN` を設定し、アプリのポートはホスト内に限定するようREADMEが案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Pagesで定時スナップショットを表示するには、リポジトリの **Settings → Pages → Build and deployment → Source** で **GitHub Actions** を選び、**Actions → Snapshot to Pages → Run workflow** から初回実行します。以降は2時間ごとの予定で実行されますが、GitHub側で遅延または停止する場合があります。公開ページはURLを知る人が閲覧でき、ローカル看板のアクセストークンは適用されません。

## 変更履歴

- 2026-12-05: 初回登録
