---
name: "Status Trio"
genre: "other"
url: "https://github.com/lingyired/status-trio"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はWi-Fi切替と読める説明を含むが、READMEではネットワーク間の切替はシステム設定で行うと明記している。 unverified。実用性・再現性は未確認。macOS 13は展開対象で、Venturaでの実行検証は保留。充電上限の解除はmacOS 26.4以降の対応Apple silicon Macに限定される。"
repo: "lingyired/status-trio"
stars: 2540
forks: 139
open_issues: 46
size_kb: 55031
language: "Swift"
created: "2026-09-12"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/fhwofjow51260/status/2133904398724252128"]
fetched_at: "2026-12-23T11:02:22.750932+00:00"
---

# Status Trio

## 出来ること

- Wi-Fi・バッテリー・音量をメニューバーやDockのアイコンに統合。作者によると、Bluetooth機器の接続切替、対応機器の電池残量表示、音声入出力の選択、CPU・メモリ・ネットワーク速度などの追加表示が可能。外部ディスプレイの音量制御はハードウェアと接続方式に依存する。

## 目的・背景

- 複数のシステム状態を省スペースで確認し、詳細パネルから関連操作を行うためのmacOSネイティブアプリ。作者はAppleとは独立したプロジェクトと説明している。

## 依存関係

- Homebrewは任意。GitHub ReleasesのDMGからもインストールできる。アプリ内更新にはSparkleを使用。Bluetoothパネルの初回利用時にはBluetooth権限が必要。

## 実行条件

- Apple Silicon・Intel向けUniversalビルド。macOS 13が展開対象で、Venturaでの実行検証は保留。Bluetooth機器の電池情報は機器と接続状態に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrewで `brew install --cask status-trio` を実行する。手動の場合は公式Releasesから `StatusTrio-*.dmg` を取得し、アプリを `/Applications` に移す。表示位置や中央アイコンはSettingsで設定する。

## 変更履歴

- 2026-12-23: 初回登録
