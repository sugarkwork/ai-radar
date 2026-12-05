---
name: "KIKUmap"
genre: "other"
url: "https://github.com/tang1693/KIKUmap"
repo: "tang1693/KIKUmap"
license: "MIT"
stars: 580
language: "Swift"
created: "2026-10-28"
updated: "2026-11-22"
forks: 21
open_issues: 1
commits_30d: 94
commit_cadence: "daily"
commits_90d: 94
size_kb: 221841
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/awe0_io/status/2119684159916622255"]
fetched_at: "2026-11-23T15:20:59.857614+00:00"
---

# KIKUmap

> 出典の確認日時: 2026-11-23 15:20 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ClaudeとChatGPTのデスクトップアプリにピン留めしたチャットとClaude Codeのセッションをトピック別に整理するマインドマップ型アプリ。メニューバーに実行中・完了・対応待ちの状態を表示し、チャットの検索、タグ付け、タイムライン表示、Claudeチャットのファイル書き出し・取り込み、PDF出力、バックアップ、統計表示に対応するとREADMEに記載されている。

## 目的・背景

- ClaudeやChatGPTのチャットの進行状況をメニューバーで把握し、トピックごとに整理するためのmacOSアプリ。

## 依存関係

- READMEではSwiftとAppKitのみを使用し、サードパーティコードや外部依存なしと説明されている。ソースからビルドする場合はXcode Command Line Toolsが必要。

## 実行条件

- macOS 13以降。配布DMGはApple siliconとIntelに対応するとREADMEに記載。デスクトップウィジェットはmacOS 14以降。初回起動時は未公証のためmacOSの「プライバシーとセキュリティ」から「このまま開く」操作が必要で、チャット一覧を読むためアクセシビリティ許可が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: GitHub ReleasesからKikumap.dmgを入手し、KIKUmapをApplicationsへドラッグする。初回起動時にmacOSが確認できない旨を表示した場合は、システム設定の「プライバシーとセキュリティ」から「このまま開く」を選び、案内に従ってアクセシビリティを許可する。ClaudeまたはChatGPTで追跡するチャットをピン留めする。ソースからビルドする場合はXcode Command Line Toolsを用意し、リポジトリを取得してInstall.commandを開く。

## 変更履歴

- 2026-12-05: 初回登録
