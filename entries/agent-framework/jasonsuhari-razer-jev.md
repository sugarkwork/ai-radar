---
name: "razer-jev"
genre: "agent-framework"
url: "https://github.com/jasonsuhari/razer-jev"
repo: "jasonsuhari/razer-jev"
license: "unknown"
stars: 1
language: "Swift"
created: "2026-11-12"
updated: "2026-11-12"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 358
archived: false
flags: ["unverified"]
risk_notes: "README記載の実行条件はmacOS 14以降、Xcode command line tools、TypeSafe APIキー、Input MonitoringとScreen & System Audio Recordingの権限、およびRazer Cobraです。README記載の手順や動作は独立検証していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2123770926877552734"]
fetched_at: "2026-12-26T02:29:44.458107+00:00"
---

# razer-jev

## 出来ること

- ポインター下の画面をキャプチャし、Jevに画像内容を判定させ、その回答に応じてRazer Cobraのライトの色を変更します。JSONファイルで判定モードを追加できます。

## 目的・背景

- 画面上の内容に応じてマウスのライトを変えるアプリです。READMEによると、Razer公式ソフトウェアは使わず、OpenRazerで調べられたUSBコマンドをアプリから直接送信します。

## 依存関係

- TypeSafe APIキーが必要です。READMEには、キーを環境変数TYPESAFE_API_KEYまたはmacOS Keychainから読み込むとあります。

## 実行条件

- macOS 14以降とXcode command line toolsが必要です。画面を見るためのScreen & System Audio Recording権限と、マウス操作のためのInput Monitoring権限を求めます。READMEではRazer Cobraを対象としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリの`build.sh`を実行してアプリをビルドし、TypeSafe APIキーをKeychainに登録してアプリを開く流れです。モードを追加する場合はアプリの「+ add ur own mode」からモードフォルダーを開き、例にならってJSONファイルを保存します。

## 変更履歴

- 2026-12-26: 初回登録
