---
name: "Muse Local Gateway"
genre: "other"
url: "https://github.com/Toddoward/muse-local-gateway"
repo: "Toddoward/muse-local-gateway"
license: "Apache-2.0"
stars: 19
language: "Python"
created: "2026-10-12"
updated: "2026-10-12"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 16
size_kb: 191
archived: false
flags: ["unverified"]
risk_notes: "READMEはWindows 11 + Docker Desktopで15項目のスモークチェック済み、LinuxはCIで確認と記載。これらは作者の報告であり、独立実測ではない。macOSのファイル・シェル対応とLinuxの対応はREADMEに記載があるが、個別環境での動作は未確認。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/WillyK09174840/status/2136101347883897247"]
fetched_at: "2026-12-24T15:30:24.604915+00:00"
---

# Muse Local Gateway

## 出来ること

- MuseがプライベートなTailscaleネットワークを通じて、ローカルPC上で指定した共有フォルダにファイルを置き、サンドボックス化されたシェルでコマンドを実行できるようにする。READMEでは、シェルはコンテナ内で動作し、既定ではインターネットへプロキシ経由で接続し、LANやtailnet、ホストへの接続を遮断すると説明されている。

## 目的・背景

- Muse Secure VMからローカルPC上のプロジェクトフォルダやUSB接続機器へアクセスできない点を補うためのローカル作業環境。Muse Gadgetsのような画面・音声・センサー向けの仕組みとは別に、ファイル操作とコマンド実行を提供する。非公式のコミュニティプロジェクトで、Meta製・公認・サポート対象ではない。

## 依存関係

- Docker（Windows/macOSではDocker Desktop）、Tailscaleアカウント、Museが必要。WindowsでUSBシリアルを使う場合はusbipd-winが必要。

## 実行条件

- README記載のファイル・シェル対応OSはLinux、Windows（Docker Desktop）、macOS（Docker Desktop）。USBシリアルはLinuxとusbipd-win導入済みWindowsに対応し、macOSは非対応。コンテナなしのDirect moduleはLinux/macOSでexperimental、Windows非対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Tailscale管理画面で `examples/tailnet-acl.hujson` のACLを設定し、`tag:muse-gw` の認証キーを作成する。リポジトリをcloneしてLinux/macOSでは `./setup/setup.sh`、Windowsの管理者PowerShellでは `.setup\setup.ps1` を実行する。表示された案内をMuseに渡し、Museがskillを導入した後、tailnet内のMuseデバイスに `tag:muse` を付ける。

## 変更履歴

- 2026-12-24: 初回登録
