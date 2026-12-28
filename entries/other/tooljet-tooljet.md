---
name: "ToolJet"
genre: "other"
url: "https://github.com/ToolJet/ToolJet"
repo: "ToolJet/ToolJet"
stars: 41426
forks: 5536
open_issues: 1018
size_kb: 1837161
language: "HTML"
created: "2021-03-30"
updated: "2026-12-25"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137076512754934185"]
fetched_at: "2026-12-28T00:20:30.695568+00:00"
---

# ToolJet

## 出来ること

- 公式READMEによると、既存のデータベース、API、SaaSと接続し、管理画面、ダッシュボード、業務アプリなどの社内ツールを構築できる。Community Editionにはビジュアルビルダー、複数ページのアプリ、90以上のデータソース、JavaScriptとPythonの実行機能が記載されている。自然言語からのアプリ生成などToolJet AIの機能はEnterpriseとして記載されている。

## 目的・背景

- 社内ワークフロー向けのツールや業務アプリを構築するためのオープンソースプラットフォーム。ToolJet Cloudの利用またはセルフホストが案内されている。

## 依存関係

- 公式READMEのDocker起動例ではDockerを使用し、`tooljet/try:ee-lts-latest`イメージを指定している。その他の依存関係はこのREADME記載範囲では確認できない。

## 実行条件

- READMEの簡易起動例はLinux/amd64向けで、ポート80を公開し、`tooljet_data`ボリュームを`/var/lib/postgresql/13/main`にマウントしてDockerコンテナを起動する。セルフホストの各環境向け手順は公式デプロイ文書に案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerを用意し、公式README記載のコマンドを実行する。`docker run --name tooljet --restart unless-stopped -p 80:80 --platform linux/amd64 -v tooljet_data:/var/lib/postgresql/13/main tooljet/try:ee-lts-latest`。本番利用ではLTS版を選ぶことをREADMEが推奨している。

## 変更履歴

- 2026-12-28: 初回登録
