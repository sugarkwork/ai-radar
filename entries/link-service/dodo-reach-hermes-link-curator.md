---
name: "Hermes Link Curator"
genre: "link-service"
url: "https://github.com/dodo-reach/hermes-link-curator"
flags: ["unverified"]
risk_notes: "READMEによるとダッシュボードに認証機能はありません。localhost、LAN、Tailscale内での利用を想定し、公開インターネットへ直接公開しないよう案内されています。実用性・再現性は独立確認していません。"
repo: "dodo-reach/hermes-link-curator"
stars: 149
forks: 8
open_issues: 0
size_kb: 23586
language: "HTML"
created: "2026-06-05"
updated: "2026-06-06"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2135586249020694801"]
fetched_at: "2026-12-23T05:45:45.950426+00:00"
---

# Hermes Link Curator

## 出来ること

- Hermes AgentにURLを渡し、内容を取得してタグ・要約付きのMarkdownとしてローカルvaultへ保存する構成です。FastAPI製ダッシュボードで一覧、カレンダー、検索、タグ、日別ページ、タググラフ、JSON統計を閲覧できます。これらはREADMEに記載された機能です。

## 目的・背景

- READMEでは、Hermes Agentをリンク整理用の「librarian」として使い、保存したリンクをObsidian風のダッシュボードから閲覧する個人用システムとして紹介しています。機能や用途の説明は作者による記述です。

## 依存関係

- README記載の要件はHermes Agent、Python 3.10以降、Bash互換シェルです。ダッシュボードはFastAPIアプリとして説明されています。

## 実行条件

- macOSとLinuxをサポートし、WindowsはWSL経由なら動作する見込み、Windowsネイティブはインストーラー未対応とREADMEにあります。インストーラーとプロファイルのパスは `~/.hermes/...` を前提とします。ダッシュボードは既定で127.0.0.1にバインドし、認証機能はありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは、Hermes Agentに「Install https://github.com/dodo-reach/hermes-link-curator — follow the AGENT_GUIDE.md.」と依頼する方法、またはリポジトリで `./install.sh` を実行する方法を案内しています。導入後はエージェントに `archive <URL>` と依頼して保存できます。ポート変更はプロファイル内のdashboardで `./start.sh 8091` を実行します。同一LANからアクセスする設定例は `ARCHIVE_HOST=0.0.0.0 ./start.sh 8090` です。認証なしのため公開インターネットへ直接公開しないようREADMEが注意しています。

## 変更履歴

- 2026-12-23: 初回登録
