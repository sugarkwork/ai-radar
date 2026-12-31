---
name: "Sub-Store Cloudflare"
genre: "other"
url: "https://github.com/realchendahuang/sub-store-cloudflare"
repo: "realchendahuang/sub-store-cloudflare"
license: "AGPL-3.0"
stars: 343
language: "TypeScript"
created: "2026-06-26"
updated: "2026-12-19"
forks: 127
open_issues: 3
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 26
size_kb: 1973
archived: false
flags: ["unverified"]
risk_notes: "READMEではCloudflare無料版の範囲を意識して設計・検証したとしていますが、利用枠やアカウント条件の詳細はこの資料では確認していません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/bkdgiffug/status/2125947682199920893"]
fetched_at: "2026-12-31T13:32:23.612576+00:00"
---

# Sub-Store Cloudflare

## 出来ること

- READMEによると、複数のリモート購読URLやローカルノードをCloudflare Worker上で管理し、ノードのフィルタリング、名前変更、削除、重複排除、並べ替えなどを行って、クライアント向けの購読リンクを作成できます。Mihomo、sing-box、Surgeなど複数形式の入力・出力に対応すると記載されています。

## 目的・背景

- 複数のプロキシ購読、自作ノード、ノード処理、分流テンプレートを自身のCloudflare Workerにまとめ、クライアントには単一の購読リンクを渡すためのプロジェクトです。

## 依存関係

- READMEに記載された構成要素はCloudflare Workers、Workers Static Assets、Worker API、D1、Worker Secretsです。対話式CLIにはGit、Node.js 22以降、Corepackが必要です。

## 実行条件

- Cloudflare上へのデプロイが必要です。READMEには、Deployボタン、対話式CLI、CLI簡易モード、Wranglerによる手動デプロイの方法が記載されています。対話式CLIはGit、Node.js 22以降、Corepackを前提とします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの3段階手順では、まず異なるランダムTokenを2つ生成し、Deploy to Cloudflareからデプロイします。CloudflareがWorkerとD1を作成してビルド・デプロイを実行する際、2つのTokenをSecretとして設定します。デプロイ後、WorkerのURLに `/#token=<SUB_STORE_ADMIN_TOKEN>` を付けて管理画面を開きます。

## 変更履歴

- 2026-12-31: 初回登録
