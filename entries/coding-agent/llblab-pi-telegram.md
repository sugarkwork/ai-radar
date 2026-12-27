---
name: "pi-telegram"
genre: "coding-agent"
url: "https://github.com/llblab/pi-telegram"
repo: "llblab/pi-telegram"
license: "MIT"
stars: 163
language: "TypeScript"
created: "2026-04-07"
updated: "2026-12-25"
forks: 76
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 31019
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2124759935502221528"]
fetched_at: "2026-12-27T10:06:32.216171+00:00"
---

# pi-telegram

## 出来ること

- READMEでは、実行中のPiセッションをTelegramのプライベートDMから操作するランタイムアダプターとして説明されている。プロンプト送信とキュー投入、進行状況のプレビュー、最終返信やファイルの受信、音声・画像・ファイル等のPiへの入力、キュー操作に対応すると記載。Threaded Modeでは複数のPiインスタンスを同一ボットからTelegramスレッドに紐づけられる。

## 目的・背景

- READMEによると、端末で開始・管理したPiの作業を、離席中にTelegramから継続して確認するための仕組み。リモート端末やシェルではなく、Piの実行中インスタンスとセッションに紐づく安全な操作面として設計され、任意のTUIコマンド転送や隠れたPiプロセス起動は行わないと説明されている。

## 依存関係

- READMEに記載された公式サポート対象ホストはPiのみで、Pi 1.0.0以降が必要。Telegramボットを作成し、そのBot Tokenを設定する。READMEは、Piのパッケージマニフェスト経由でTelegram Skillsを読み込むと説明している。

## 実行条件

- README記載の手順では、Pi内で `/telegram-setup` を実行してBot Tokenを設定し、`/telegram-connect` でPiインスタンスとアクティブセッションを接続する。その後、TelegramでボットとのDMを開き `/start` を送信してアカウントをペアリングする。最初にペアリングしたアカウントが所有者になるため、ボットを非公開にしてすぐに `/start` するか、`allowedUserId` を設定するようREADMEは案内している。Threaded Modeやゲストモード等はBotFather側で有効化が必要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに記載された流れ：1) TelegramのBotFatherで `/newbot` を実行してボットを作成しTokenを取得。2) Pi内で `/telegram-setup` を実行してTokenを設定。3) `/telegram-connect` を実行してPiインスタンスとセッションを接続。4) ボットとのDMで `/start` を送信してペアリング。複数インスタンスを同じボットで使う場合はThreaded Modeを有効にする。

## 変更履歴

- 2026-12-27: 初回登録
