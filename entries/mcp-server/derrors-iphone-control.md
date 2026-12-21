---
name: "iphone-control"
genre: "mcp-server"
url: "https://github.com/Derrors/iphone-control"
repo: "Derrors/iphone-control"
license: "MIT"
stars: 700
language: "Rust"
created: "2026-11-01"
updated: "2026-12-20"
forks: 119
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 13942
archived: false
flags: ["unverified"]
risk_notes: "iOS 17〜26のWebDriverAgent署名、iOS 27以降のネイティブ制御、無線接続や各種エージェント機能の実用性は、この確認では独立検証していません。README記載の対応条件・機能の範囲で参照してください。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/fhwofjow51260/status/2134862172417060996"]
fetched_at: "2026-12-21T05:40:23.096568+00:00"
---

# iphone-control

## 出来ること

- 公式READMEは、Linux/macOSからiPhone/iPadをUSBまたはWi-Fiで操作する単一のRustバイナリとして説明しています。画面の読み取り、タップやキー入力、アプリ起動などをMCPツールで行い、最大20ステップを`iphone_batch`でまとめて実行できると記載されています。iOS 27以降はネイティブ制御、iOS 17〜26はWebDriverAgentを使うという説明です。これらはREADME記載の機能であり、独立した実機検証結果ではありません。

## 目的・背景

- AIエージェントから実機のiPhone/iPadを操作するためのMCPサーバーです。READMEは、利用者が実行中の操作を一時停止・引き継ぎ・方向修正でき、支払い・削除・送信の前に人の承認を要求する設計だと説明しています。

## 依存関係

- READMEによると、Linuxでは`usbmuxd`が必要です。インストーラーの検証にはPython 3とOpenSSL 3が必要とされています。iOS 26以前では無料Apple IDを使ってWebDriverAgentを署名する要件が記載されています。

## 実行条件

- README記載の条件は、iOS 17以降のiPhone/iPad、データ通信対応ケーブル、macOS 11以降またはx86_64/arm64のLinuxです。iOS 26以前では無料Apple IDが必要とされています。Intel MacビルドについてはRosetta上でのみテスト済みとのREADME記載があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、macOS/Linux向け署名済みインストーラー、Homebrew、またはDebian/Ubuntu向けパッケージから導入し、端末を接続して`iphone-control`を実行する手順です。初回起動時の案内に従ってペアリング、Developer Mode、バックグラウンドサービス、Claude Code/Codexへの登録を行います。Wi-Fi利用は端末をUSB接続した状態で`iphone-control wifi on`を実行してからケーブルを外す手順が記載されています。

## 変更履歴

- 2026-12-21: 初回登録
