---
name: "Swipterm"
genre: "other"
url: "https://github.com/swipt-automation/Swipterm"
repo: "swipt-automation/Swipterm"
license: "unknown"
stars: 392
language: "Swift"
created: "2026-11-22"
updated: "2026-12-22"
forks: 37
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1850
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとApp StoreとTestFlightから削除済みです。記載されたサイドロード、TrollStore、脱獄環境向けの導入経路や最新リリースの利用可否は、この資料だけでは確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2134092535500878093"]
fetched_at: "2026-12-22T22:45:19.963888+00:00"
---

# Swipterm

## 出来ること

- 公式READMEは、組み込みディストリビューションまたは独自rootfsからARM64 Linuxカーネルを起動できること、SwiptermKitのARM64エミュレーター、サイドロード版での任意JIT、libghosttyを使ったiOSネイティブ統合のGhosttyターミナルを機能として説明しています。性能表はREADME記載の単回ベンチマークで、独立実測ではありません。

## 目的・背景

- iOS上でLinux環境とGhosttyベースのターミナルを提供するプロジェクトです。

## 依存関係

- READMEに記載された構成要素は、SwiptermKitのカスタムARM64エミュレーターとlibghosttyです。追加の依存関係はこの資料では確認できません。

## 実行条件

- READMEはiOS向けと説明しています。JITはサイドロード版で自動有効化される機能として記載されています。ベンチマーク例は脱獄済みiPhone 15 Pro、iOS 17.3.1、アクティブ冷却環境です。一般の対応OS・端末条件はREADMEの提示範囲では不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入経路は、GitHub ReleasesのIPAを使うサイドロード、TrollStore向けTrollAppsソース、脱獄環境向けAPTリポジトリです。コンテナ一覧は `swipterm container list`、切替は `swipterm container switch <name-or-id>`。バックグラウンド実行はターミナルで `swipterm caffeinate` を実行します。READMEによると切替時は現在のコンテナのセッションが終了し、選択したコンテナが起動します。

## 変更履歴

- 2026-12-22: 初回登録
