---
name: "AirCursor"
genre: "other"
url: "https://github.com/m-afham/AirCursor"
repo: "m-afham/AirCursor"
license: "MIT"
stars: 297
language: "Swift"
created: "2026-11-04"
updated: "2026-11-10"
forks: 35
open_issues: 3
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 15
size_kb: 8271
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/awe0_io/status/2120480276417478790"]
fetched_at: "2026-12-02T20:26:30.645873+00:00"
---

# AirCursor

## 出来ること

- AirPodsの頭部動作でMacのポインタを操作する。頭を向けて移動し、ポインタをボタンなどの上に一定時間置いてクリック、AirPodsのステム押下で左・右クリックやスクロール、うなずきで左クリック、頭を振って一時停止・再開ができる。傾きなどの動作も割り当て可能。これらはREADMEに記載された機能で、独立した実機検証はしていない。

## 目的・背景

- 追加ハードウェアやカメラを使わず、AirPodsのモーションセンサーを利用してMacをハンズフリーで操作することを目的とする。

## 依存関係

- macOS 15 Sequoia以降と、頭部トラッキング対応のAirPods Pro、AirPods Max、AirPods（第3世代以降）、またはBeats Fit Proが必要。ポインタ操作・クリック・スクロールにはアクセシビリティ権限、頭部動作の取得にはモーション権限、ヘッドホンの一覧・接続にはBluetooth権限を使う。

## 実行条件

- Apple siliconまたはIntel搭載Macが対象。AirPodsがMacで音声を再生しているデバイスである必要がある。ソースからビルドする場合はXcode 16以降が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: GitHub Releasesの最新AirCursor.zipをダウンロードし、展開してAirCursorをApplicationsへ移動して起動する。初回ガイドに従って権限を許可し、AirPodsを接続する。配布物は実行していない。

## 変更履歴

- 2026-12-04: 初回登録
