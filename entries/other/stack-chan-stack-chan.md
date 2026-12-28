---
name: "Stack-chan"
genre: "other"
url: "https://github.com/stack-chan/stack-chan"
repo: "stack-chan/stack-chan"
license: "Apache-2.0"
stars: 1980
language: "TypeScript"
created: "2021-06-06"
updated: "2026-12-28"
forks: 270
open_issues: 105
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 795367
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/hsianghui/status/2137242288422363243"]
fetched_at: "2026-12-28T03:30:27.776003+00:00"
---

# Stack-chan

## 出来ること

- M5Stack向けのJavaScript駆動ロボット用ファームウェアと、ブラウザー上の設定・MOD作成ツールを提供。MODギャラリーからMODを試してシミュレーターで実行したり、対応デバイスにインストールしたりできる。Blocklyエディター、3Dモデル付きシミュレーター、顔パーツ編集ツール、BLE経由のMediaPipe顔・手トラッキング機能もREADMEに記載。リポジトリには3Dプリント用ケースモデルと回路図も含まれる。

## 目的・背景

- M5Stackを使うオープンソースのロボットプロジェクト。READMEではM5StackChan CoreS3を標準構成として案内し、ファームウェア、ユーザーアプリ（MOD）、ブラウザーツール、ケース、回路図を提供すると説明している。

## 依存関係

- README記載の初回利用手順では、M5StackChanとデータ通信対応USBケーブル、ChromeまたはEdgeを使ってブラウザーのファームウェアインストーラーを開く。手順上、Moddable SDKやESP-IDFのインストールは不要。

## 実行条件

- 配布ファームウェアの対応対象はM5Stack、M5Stack Core2、M5Stack CoreS3、M5StackChan CoreS3。標準構成はM5StackChan CoreS3。README記載のブラウザーツールはChromeまたはEdgeでの利用を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. M5StackChanを用意する。READMEでは標準のM5StackChan AI Desktop Robot（K151）で開始でき、ジョイスティックリモコンは任意としている。2. データ通信対応USBケーブルでコンピューターに接続し、ChromeまたはEdgeでWeb firmware installerを開いて「M5StackChan CoreS3」を選択する。3. MOD GalleryでMODを選び、シミュレーターで実行するかデバイスにインストールする。Blocklyサンプルはブロックエディターで開いて編集できる。なお、このリポジトリのファームウェアを書き込むとM5Stack付属の工場出荷時ファームウェアが置き換わる。復元方法はM5Stack製品ドキュメントとM5Burnerを使う手順としてREADMEが案内している。

## 変更履歴

- 2026-12-28: 初回登録
