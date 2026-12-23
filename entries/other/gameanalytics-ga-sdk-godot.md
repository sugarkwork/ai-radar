---
name: "GA-SDK-GODOT"
genre: "other"
url: "https://github.com/GameAnalytics/GA-SDK-GODOT"
flags: ["unverified"]
risk_notes: "READMEによるとデスクトップでは広告イベントが破棄され、外部ユーザーIDはinit前のみ設定可能。投稿にある失敗回数などの個別指標の集計仕様は添付READMEでは確認できない。"
repo: "GameAnalytics/GA-SDK-GODOT"
stars: 67
forks: 12
open_issues: 3
size_kb: 390429
language: "Objective-C"
created: "2020-07-01"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 25
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Maxdkhye/status/2135609851850195149"]
fetched_at: "2026-12-23T22:10:37.729447+00:00"
---

# GA-SDK-GODOT

## 出来ること

- GameAnalyticsをGodotに接続するSDK。READMEのサンプルでは対応イベントの送信、ユーザーID、A/Bテスト情報、リモート設定の表示を説明している。進行イベントにはスコア付きの呼び出しもある。

## 目的・背景

- ゲーム内のイベントや進行状況を分析基盤へ送るための連携に使う。対応範囲はREADMEの記述に基づく。実用性・再現性は未確認（unverified）。

## 依存関係

- Godot 4.5以降、SCons、Python 3.6以降。

## 実行条件

- README記載の対象はWindows、macOS、Linux、Android、iOS、Web。対象プラットフォーム向けの拡張をビルドする。Androidではビルドテンプレートのインストール、WebではHTML Head IncludeへのGameAnalytics.js追加が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを複製し、ルートで `python ./build.py [platform] [debug or release]` の各引数を対象に合わせて指定する。
2. `example/addons/GameAnalytics` を自分のプロジェクトの `addons/GameAnalytics` にコピーする。
3. Godotの Project Settings → Plugins で GameAnalytics を有効化する。
4. 動作例を見る場合は `example/project.godot` を開き、Initializeを押す。

## 変更履歴

- 2026-12-23: 初回登録
