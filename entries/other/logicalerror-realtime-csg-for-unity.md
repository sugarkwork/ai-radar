---
name: "Realtime-CSG for Unity"
genre: "other"
url: "https://github.com/LogicalError/realtime-CSG-for-unity"
repo: "LogicalError/realtime-CSG-for-unity"
license: "MIT"
stars: 1019
language: "C#"
created: "2016-08-22"
updated: "2026-11-03"
forks: 112
open_issues: 68
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 4439
archived: false
flags: ["unverified"]
risk_notes: "READMEは2023年8月9日更新。Unity 6.3以降向けとしてRealtime-CSG 2.0への案内があるため、このリポジトリの現行Unityバージョンとの互換性は不明。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122600633106612726"]
fetched_at: "2026-12-22T17:26:52.322916+00:00"
---

# Realtime-CSG for Unity

## 出来ること

- READMEによると、Unity Editorで独自のブラシを使ってCSG編集し、独自の出力メッシュを生成する。既存の他のメッシュを編集する用途には対応しない。ランタイム編集およびランタイム編集APIは提供されない。

## 目的・背景

- Unity向けプラグインとして公開されている。READMEはUnity 6.3以降のサポートを探している場合、Realtime-CSG 2.0を参照するよう案内している。

## 依存関係

- Git経由で導入する場合はGitのインストールが必要。その他の依存関係はREADMEに記載なし。

## 実行条件

- README記載の対応プラットフォームはWindows x64とmacOS。Linuxは開発中の計画として記載され、ARMプラットフォームは非対応とされている。Unityの対応バージョンはREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのUPM手順: UnityのWindow/Package Managerを開き、左上の「+」から「Install package from Git URL」を選択し、`https://github.com/LogicalError/realtime-CSG-for-unity.git`を入力する。手動導入ではリポジトリのZIPを取得し、展開したフォルダをAssetsまたはPackages内に置いて`RealtimeCSG`に名前を変更する。

## 変更履歴

- 2026-12-22: 初回登録
