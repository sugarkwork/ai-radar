---
name: "Self-hosted LiveSync"
genre: "other"
url: "https://github.com/vrtmrz/obsidian-livesync"
flags: ["unverified"]
risk_notes: "Self-hosted LiveSyncは公式Obsidian Syncと併用・同期できない。モバイルでCouchDBを使う場合はHTTPSが必要。README記載の料金例や無料枠は変更される可能性があり、構成に応じた再計算が必要。"
repo: "vrtmrz/obsidian-livesync"
stars: 13272
forks: 540
open_issues: 284
size_kb: 38449
language: "TypeScript"
created: "2021-10-12"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/bitmeowAI/status/2122324355917213927"]
fetched_at: "2026-12-22T01:54:13.442654+00:00"
---

# Self-hosted LiveSync

## 出来ること

- Obsidian互換プラットフォーム間でVaultを同期するコミュニティ開発プラグイン。CouchDBまたはオブジェクトストレージを使う中央同期と、WebRTCによるP2P同期に対応する。READMEによると、差分チャンクの転送、単純な競合の自動マージ、エンドツーエンド暗号化にも対応する。これらはREADMEが説明する機能であり、この候補の独立した実機検証結果ではない。

## 目的・背景

- 同期先を自分で選び、ノートを複数端末で同期する用途。同期はバックアップの代わりにはならず、誤削除も他端末へ反映される可能性があるため、READMEは別途バックアップを勧めている。

## 依存関係

- 選択した同期方式に応じて、CouchDB、S3互換などのオブジェクトストレージ、またはP2P用のシグナリングリレーを利用する。オブジェクトストレージ方式ではCouchDBは不要。P2Pは中央ストレージなしで使えるが、端末の発見にシグナリングリレーが必要。

## 実行条件

- Obsidian互換プラットフォームで利用する。CouchDBとオブジェクトストレージは中央保存方式として選択でき、WebRTC P2Pは別に接続方式として選べる。READMEではモバイルのCouchDB接続にHTTPSが必要とされている。公式Obsidian Syncとは互換性がなく、iCloudを含む他の同期手段との同時有効化もREADMEは避けるよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 同期方式を選ぶ。中央保存ならCouchDBまたはオブジェクトストレージ、中央サーバーなしならWebRTC P2Pを選択する。2. 選んだ方式の公式ガイドに従ってバックエンドを準備する。READMEはCouchDB向けに自前サーバー、Fly.io、IBM Cloudant、オブジェクトストレージ向けにCloudflare R2、Amazon S3、MinIOのガイドを案内している。P2Pでは通信モデルを確認してからP2Pセットアップガイドに進む。3. プラグインを導入・更新する前にVaultをバックアップする。

## 変更履歴

- 2026-12-22: 初回登録
