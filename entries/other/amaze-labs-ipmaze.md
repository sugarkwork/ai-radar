---
name: "IPMaze"
genre: "other"
url: "https://github.com/amaze-labs/IPMaze"
repo: "amaze-labs/IPMaze"
license: "AGPL-3.0"
stars: 325
language: "TypeScript"
created: "2024-03-07"
updated: "2026-12-24"
forks: 17
open_issues: 24
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 29689
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/fhwofjow51260/status/2135743730799829070"]
fetched_at: "2026-12-24T03:55:53.626453+00:00"
---

# IPMaze

## 出来ること

- ネットワーク、IPアドレス、ホスト、仮想マシン、スイッチとポート、Wi-Fi、VPNなどをWeb UIとREST APIで管理できます。アドレス使用状況やDHCPプール、ゲートウェイ、次の空きアドレスを表示し、サイトごとの配線図や論理ネットワーク図を作成できます。図はPNG、SVG、Excalidraw形式で出力できます。

## 目的・背景

- ホームラボおよび小規模ネットワーク向けのセルフホスト型IPアドレス管理ツールです。READMEでは、ネットワーク資産を一元管理し、アドレス状況や機器間の接続を把握する用途が説明されています。

## 依存関係

- Quick startではDockerとComposeプラグインが必要です。SQLiteを既定のデータベースとして使用し、PostgreSQLも選択できます。

## 実行条件

- README記載のQuick startでは、`ghcr.io/amaze-labs/ipmaze:latest`コンテナをComposeで起動し、`.env`に`SECRET_KEY`を設定します。起動後に初回アカウントを登録できます。登録を閉じる場合は`REGISTRATION_ENABLED=false`を設定します。サーバー構成やリバースプロキシ、PostgreSQLの詳細はREADMEからリンクされたInstallation文書を参照する案内があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCompose例を`docker-compose.yml`として保存し、`.env`に`SECRET_KEY=$(openssl rand -hex 32)`を設定して、`docker compose up -d`を実行します。その後、README記載のアドレスで初回アカウントを登録します。初回登録後に登録を無効化する場合は、`.env`に`REGISTRATION_ENABLED=false`を追加して再度起動します。

## 変更履歴

- 2026-12-24: 初回登録
