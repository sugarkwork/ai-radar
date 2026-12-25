---
name: "Stats"
genre: "other"
url: "https://github.com/exelban/stats"
repo: "exelban/stats"
license: "MIT"
stars: 44236
language: "Swift"
created: "2019-05-29"
updated: "2026-12-24"
forks: 1722
open_issues: 26
commits_30d: 47
commit_cadence: "daily"
commits_90d: 100
size_kb: 63180
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RoundtableSpace/status/2136329843071746084"]
fetched_at: "2026-12-25T20:17:46.767447+00:00"
---

# Stats

## 出来ること

- macOSのメニューバーでCPU・GPU使用率、メモリ、ディスク、ネットワーク、バッテリー、センサー情報、Bluetooth機器、複数タイムゾーンの時計を表示できる。ファン制御機能もあるが、READMEでは保守対象外のレガシー機能と説明されている。

## 目的・背景

- macOSシステムの状態をメニューバーから監視するアプリ。READMEによると、センサーとBluetoothのモジュールはCPU使用率や電力への影響が比較的大きく、無効化で負荷を下げられる場合がある。効果の大きさは環境による。

## 依存関係

- READMEにアプリのビルド依存関係の一覧は記載されていない。Homebrewで導入する場合は `brew install stats` を実行する。

## 実行条件

- README記載の対応環境は、安定版のmacOS 12 (Monterey) 以降。macOSベータ版は非対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のHomebrew導入手順: ターミナルで `brew install stats` を実行する。手動導入ではGitHub Releasesから `Stats.dmg` をダウンロードし、開いてアプリケーションフォルダへ移動する。

## 変更履歴

- 2026-12-25: 初回登録
