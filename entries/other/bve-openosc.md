---
name: "OpenOSC"
genre: "other"
url: "https://github.com/bve/OpenOSC"
flags: ["unverified"]
risk_notes: "READMEは開発中のファームウェアを自己責任で導入するよう記載。USB端子は測定入力とグラウンドを共有するため、PC接続前にUSB precautionsを読むよう案内している。機器上での独立した動作確認は未実施。"
repo: "bve/OpenOSC"
stars: 1630
forks: 156
open_issues: 23
size_kb: 21680
language: "C++"
created: "2026-11-13"
updated: "2026-12-26"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132300233682153510"]
fetched_at: "2026-12-26T20:41:55.920794+00:00"
---

# OpenOSC

## 出来ること

- ZT703S・ZT706S向けのオープンソースファームウェア。2チャンネルのオシロスコープ、プロトコルデコーダ、マルチメーター、信号発生器、USB経由のSCPIリモート制御などをREADMEが案内している。

## 目的・背景

- READMEでは、対象をZT703SおよびZT706Sのハンドヘルド・オシロスコープ・マルチメーターとしている。メーカーとは独立したプロジェクトと記載。

## 依存関係

- ビルドにはPlatformIOを使用し、リポジトリのルートで `pio run` を実行する。

## 実行条件

- README記載の対応機器はZT703S・ZT706S。初回導入は機種別の2段階手順で、工場アップデーターからRecovery（`.ZTK`）を導入後、Recovery経由でファームウェア（`.OSC`）を導入する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 初回導入はREADMEから機種別のInstallationガイドに進み、Recovery導入後にOpenOSCファームウェアを導入する。既にOpenOSCを使用中の場合はUpdatingガイドを参照する。USB接続時は事前にUSB precautionsを確認する。

## 変更履歴

- 2026-12-26: 初回登録
