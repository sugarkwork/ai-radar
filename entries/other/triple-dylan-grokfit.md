---
name: "GrokFit"
genre: "other"
url: "https://github.com/Triple-dylan/GrokFit"
repo: "Triple-dylan/GrokFit"
license: "MIT"
stars: 7
language: "Python"
created: "2026-12-02"
updated: "2026-12-27"
forks: 1
open_issues: 6
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 160
archived: false
flags: ["unverified"]
risk_notes: "Botの通知・計画調整や各ウェアラブル連携の動作はREADMEの説明に基づき、独立した実機検証は未確認。ファイルはBot側の/workspaceに保存され、同アカウントの他Botからも読めるとREADMEに記載。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137073373326758191"]
fetched_at: "2026-12-28T03:33:40.970182+00:00"
---

# GrokFit

## 出来ること

- Grok Bot上で動かす30日間のコーチ用キット。Daily 3（運動・栄養・回復）の記録、30日プランの作成、ウェアラブルデータの取り込み、週次レビューなどを含む。READMEではWhoop、Oura、Fitbit、Pixel Watch、Apple Watchに対応すると説明し、それ以外は日次ログまたはエクスポートファイルで扱うとしている。

## 目的・背景

- 専用アプリやサーバーを用意せず、既存または新規のGrok Botに指示、スキル、ルーチンを設定して30日チャレンジを進める構成。

## 依存関係

- Grok BotアプリとBotがリポジトリを読み込める環境が必要。手動設定ではBotのPrivate skills機能を使う。Whoop連携は無料のWhoop developer app、Oura Gen3以降は有効なOura Membershipが必要。Fitbit/Pixel Watchの個人アプリは7日ごとの再ログインが必要とREADMEに記載。Apple WatchはiOS版Grok BotのネイティブApple Health連携を利用し、バックグラウンド同期には任意の有料webhookアプリが必要。

## 実行条件

- READMEのクイックスタートではGrok Botにリポジトリ内のSETUP-FOR-YOUR-BOT.mdを読ませてセットアップする。手動ではprofile、challengeファイル、6つのスキル、5つのルーチンをBotに設定する。データはBot側の/workspace/grokfit/data/に保存される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Grok Botに「Set up GrokFit from https://github.com/Triple-dylan/grokfit. Read SETUP-FOR-YOUR-BOT.md in that repo, follow it, then onboard me.」と送る。READMEによると、Botがキットを取得してスキルを保存し、安全確認と質問の後に30日プランを作成する。

## 変更履歴

- 2026-12-28: 初回登録
