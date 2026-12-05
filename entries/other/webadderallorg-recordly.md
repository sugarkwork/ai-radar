---
name: "Recordly"
genre: "other"
url: "https://github.com/webadderallorg/Recordly"
repo: "webadderallorg/Recordly"
license: "AGPL-3.0"
stars: 37435
language: "TypeScript"
created: "2026-03-12"
updated: "2026-11-24"
forks: 3103
open_issues: 260
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 432760
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ganfanren_ai/status/2119829579997348019"]
fetched_at: "2026-11-25T18:18:56.157937+00:00"
---

# Recordly

> 出典の確認日時: 2026-11-25 18:17 UTC ～ 2026-11-25 18:18 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 画面やアプリウィンドウの録画、マイク・システム音声の取り込み、タイムライン編集、カーソルやズームの演出、Webカメラ映像の重ね合わせ、背景・フレームの調整、MP4/GIF書き出しに対応するとREADMEに記載されています。

## 目的・背景

- READMEでは、画面録画を編集し、ズームやカーソル演出、背景付きのデモ・操作説明動画を作るデスクトップアプリとして紹介されています。

## 依存関係

- README記載のLinux向けAppImageでは、FUSE 2互換パッケージが必要になる場合があります。Ubuntu 24.04以降などでAppArmorによるユーザー名前空間の制限が原因の起動エラーには、アプリ単位のAppArmorプロファイル設定を案内しています。

## 実行条件

- README記載の対応環境はmacOS 14.0以降、Windows 10 Build 19041以降、現行のLinuxディストリビューションです。LinuxではWayland録画時にシステムの画面選択画面を使い、カーソル非表示には現時点で対応しないとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 配布先は https://github.com/webadderallorg/Recordly/releases です。Windows版はZIPを展開してRecordly.exeを開きます。Linux AppImageは実行権限を付けて起動します。FUSE関連エラー時はFUSE 2互換パッケージを導入するか、`--appimage-extract-and-run`を使う方法がREADMEにあります。Ubuntuのsandbox起動エラーに対する`--no-sandbox`はプロセス分離を弱める一時回避策として説明されており、READMEはユーザー名前空間を許可するアプリ単位のAppArmor設定を代案として案内しています。

## 変更履歴

- 2026-12-05: 初回登録
