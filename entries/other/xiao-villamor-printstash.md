---
name: "PrintStash"
genre: "other"
url: "https://github.com/xiao-villamor/PrintStash"
repo: "xiao-villamor/PrintStash"
license: "unknown"
stars: 301
language: "Python"
created: "2026-05-21"
updated: "2027-01-01"
forks: 36
open_issues: 11
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 139324
archived: false
flags: ["unverified"]
risk_notes: "投稿ではBambu、Prusa、OctoPrint等への送信に触れているが、READMEでは連携ごとに操作や制限が異なる。印刷開始前にプリンターガイドを確認し、新しいプリンターまたはファームウェアでの初回印刷は監視すること。READMEは自動テストがプリンター認証ではないと明記している。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/hsianghui/status/2138702249581044153"]
fetched_at: "2027-01-01T03:54:15.826623+00:00"
---

# PrintStash

## 出来ること

- ローカルフォルダー、NAS、S3内の3Dプリント用モデルを一つのライブラリで管理し、メッシュとG-codeをプレビューできます。スライサー設定の比較、既知の良好なリビジョンの記録、材料費・機械費の見積もり、複数プリンターへのジョブ送信に対応するとREADMEは説明しています。Moonraker/Klipper、Bambu LAN、PrusaLink、OctoPrint等の連携があります。モデルのスライスやG-codeの安全性検証は行いません。

## 目的・背景

- 3Dプリントのモデル管理からプリンターへのジョブ送信までを自己ホスト環境で扱うワークスペースとしてREADMEに記載されています。

## 依存関係

- クイックスタートではDockerとComposeプラグインが必要です。標準構成は単一コンテナー、SQLite、`/data`の永続ボリュームです。

## 実行条件

- AMD64またはARM64ホストが必要で、READMEは開始時に1 GB RAM、メッシュが大きい場合は2 GB以上を推奨しています。リモートアクセスではTLSとアクセス制御を設定するよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、作業ディレクトリを作成し、最新リリースのComposeファイルを取得、`PRINTSTASH_VERSION`を設定して`docker compose up -d`を実行するものです。起動後に管理者アカウントを作成します。初回登録アカウントが管理者になるため、信頼できるネットワークでアクセスを制限してセットアップするようREADMEに注意があります。

## 変更履歴

- 2027-01-01: 初回登録
