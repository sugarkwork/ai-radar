---
name: "Crisp"
genre: "other"
url: "https://github.com/didriksg/Crisp"
repo: "didriksg/Crisp"
license: "MIT"
flags: ["unverified"]
risk_notes: "機能・効果は公式READMEの説明に基づく。独立した実機検証は行っていない。DDCによる調光など一部機能はディスプレイや接続環境に依存する。"
stars: 2839
forks: 152
open_issues: 27
size_kb: 20638
language: "Swift"
created: "2026-07-22"
updated: "2026-12-25"
archived: false
commits_30d: 92
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ruyi3699/status/2125000188641345606"]
fetched_at: "2026-12-27T18:21:46.907348+00:00"
---

# Crisp

## 出来ること

- 公式READMEによると、外部ディスプレイのHiDPI解像度と拡大率、DDCまたはソフトウェアによる輝度調整、音量、ディスプレイ配置、入力切替、ICCプロファイル、HDR、画像調整、仮想ディスプレイをメニューバーから操作できます。解像度・輝度・配置などをプリセットとして保存でき、Shortcutsや付属のcrispctlからも操作できます。これらはREADMEに記載された機能説明で、独立した動作検証ではありません。

## 目的・背景

- READMEは、macOSの外部ディスプレイ制御をメニューバーにまとめる無料・オープンソースの代替アプリとしてCrispを説明しています。作者は、HiDPI拡大、DDC輝度調整、プリセット、仮想ディスプレイなどを提供するとしています。

## 依存関係

- READMEにソフトウェア依存関係の一覧はありません。スムーズスケーリングを有効にする場合は、macOSが保護するディスプレイオーバーライド領域へのファイル配置に管理者パスワードが必要と記載されています。輝度キーの振り分けや音量ショートカットにはアクセシビリティ権限が必要です。

## 実行条件

- README記載の対応OSはmacOS 14（Sonoma）以降です。DDCによるハードウェア輝度・音量・入力切替は、ディスプレイと接続環境の対応状況に左右されます。

対応言語: アプリの対応言語として英語、簡体字中国語、繁体字中国語を記載。（出典: https://github.com/didriksg/Crisp）
日本語対応: READMEに列挙されたアプリ対応言語は英語、簡体字中国語、繁体字中国語。日本語対応の記載はなく、対応の有無は不明。（出典: https://github.com/didriksg/Crisp）

## 最短手順

- Homebrewでは `brew install --cask crisp` でインストールできます。READMEには、公式リリースからCrisp.dmgを取得してApplicationsへドラッグする方法も記載されています。

## 変更履歴

- 2026-12-27: 初回登録
