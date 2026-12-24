---
name: "EdgeSSH"
genre: "other"
url: "https://github.com/aozorae/EdgeSSH"
repo: "aozorae/EdgeSSH"
license: "Apache-2.0"
stars: 673
language: "TypeScript"
created: "2026-09-18"
updated: "2026-12-19"
forks: 301
open_issues: 2
commits_30d: 31
commit_cadence: "daily"
commits_90d: 85
size_kb: 3573
archived: false
flags: ["unverified"]
risk_notes: "添付READMEは「快速部署」の途中で終わっているため、完全なデプロイ前提条件と手順は確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/fhwofjow51260/status/2136096052449014054"]
fetched_at: "2026-12-24T16:47:38.123511+00:00"
---

# EdgeSSH

## 出来ること

- Cloudflare Workers上に自己ホストするWebSSHワークスペース。ブラウザーSSH端末、SFTPファイル管理、プロセス監視、SSH経由のHTTPサービスの一時プレビュー、ホスト管理、コマンド片段庫を備えるとREADMEに記載。CLIから既存ホストのSSH・ファイル機能も利用できる。サーバーの公開IPから大まかな位置を推定して地球表示するが、位置表示はサーバーのオンライン状態を示さない。

## 目的・背景

- SSH中継サーバーを別途維持せず、Cloudflare上に個人向けSSHワークスペースを置くことを目的としているとREADMEに記載。単一管理者向けで、メンバーやマルチテナントの仕組みはない。

## 依存関係

- README記載の構成はCloudflare Workers、Durable Objects、D1、TCP Sockets。CLI / Agent利用にはNode.js 22.12以上とcloudflaredが必要。

## 実行条件

- 自身のCloudflareアカウントにデプロイして利用する構成で、SSH接続可能なサーバーが必要。CLIログイン例ではデプロイ済みURLに対してCloudflare Accessのブラウザーログインを行う。README抜粋では完全なデプロイ前提条件までは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLI / Agent利用例: `npm --prefix cli ci`、`npm install --global ./cli`、`edgessh login --url https://ssh.example.com` の順に実行し、`edgessh hosts` でホスト一覧を確認する。コマンド実行例は `edgessh exec "主机名" --json -- 'uname -a'`、ファイル取得例は `edgessh get "主机名" /var/log/app.log ./app.log`。Node.js 22.12以上とcloudflaredが必要。

## 変更履歴

- 2026-12-24: 初回登録
