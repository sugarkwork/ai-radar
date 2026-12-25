---
name: "iOS Backup"
genre: "other"
url: "https://github.com/razeencheng/iosbackup"
repo: "razeencheng/iosbackup"
license: "AGPL-3.0"
stars: 798
language: "Go"
created: "2026-08-31"
updated: "2026-12-22"
forks: 83
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 14811
archived: false
flags: ["unverified"]
risk_notes: "コンテナに --privileged と host network などを要求します。READMEは信頼できるホスト・ネットワークでの実行と、Web UIを公開インターネットへ直接公開しないことを推奨しています。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2133188472378933690"]
fetched_at: "2026-12-25T20:42:25.369440+00:00"
---

# iOS Backup

## 出来ること

- iPhone/iPadのバックアップをブラウザーから自分のLinuxホストまたはNASへ保存するツールです。USB検出、手動・スケジュール・Wi-Fiバックアップ、バックアップ暗号化、読み取り専用のバックアップ検査に対応するとREADMEにあります。通知は任意設定で、Telegramなどを利用できます。

## 目的・背景

- 端末バックアップを自分のLinuxホストまたはNASで管理する用途向けです。READMEは単一管理者向けとしており、保存先、設定、ペアリング記録を保持する永続ディレクトリのバックアップも案内しています。

## 依存関係

- READMEのQuick startではDocker EngineとDocker Composeが必要です。実行時にはイメージ内のlibimobiledevice/netmuxdツールチェーンに依存し、特権コンテナ、host network、USBおよびudevのマウントを要求します。

## 実行条件

- 配布対象はLinuxコンテナのlinux/amd64およびlinux/arm64です。Synology DSM 7.2以降向けの導入案内もあります。READMEはWindows/macOS上でのネイティブな端末操作を約束していません。初回バックアップには、パスコードを把握したiPhone/iPad、USBデータケーブル、十分な空き容量が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Linuxホストにcompose.yamlを配置して `docker compose up -d` で起動します。2. `http://<Linux-host>:9000/` を開き、初回起動ログに表示される管理者パスワードでサインインします。3. iPhone/iPadをUSB接続してロック解除し、表示された信頼確認を承認してセットアップウィザードからバックアップします。USBバックアップ成功後、README記載のWi-Fiガイドとスケジュール設定へ進みます。

## 変更履歴

- 2026-12-25: 初回登録
