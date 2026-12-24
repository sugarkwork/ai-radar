---
name: "YUsage"
genre: "other"
url: "https://github.com/userydev/yusage"
repo: "userydev/yusage"
license: "MIT"
language: "Swift"
created: "2026-11-29"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 17275
archived: false
flags: ["unverified"]
risk_notes: "元投稿はv0.1.8を説明していますが、添付READMEはv0.1.9の仕様です。本文はREADMEで確認できるv0.1.9の内容に基づきます。ClaudeのリセットカードはDesktopのキャッシュが必要で、CLIだけでは取得できません。OpenCodeは認証設定の検出のみで利用量の読数はありません。"
stars: 1
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136030692479996324"]
fetched_at: "2026-12-24T19:26:47.174731+00:00"
---

# YUsage

## 出来ること

- macOSメニューバーからCodex、Claude Code、Geminiなどの残量とリセット時刻を比較できます。READMEでは最大4つのツールを常駐表示でき、周期リセット、公開のお知らせ、個人のリセットカード到着の通知をそれぞれ設定できると説明されています。対応クライアントと読み取り元はREADME記載のとおりです。

## 目的・背景

- READMEは、各ツールの利用量とリセット時刻を一か所で比較する用途を示しています。設定、利用量、メッセージはローカルに保存し、会話ログのスキャンやトークン分析は行わないと記載されています。

## 依存関係

- READMEでは、Geminiの利用量取得にChrome拡張v1.1.2、認可済みパネルまたは手動インポートを挙げています。Antigravityはagy 1.1.11以上が条件です。公開告知の読み取りには記載された外部フィード等を使います。その他の依存関係は添付READMEに明記されていません。

## 実行条件

- README記載の対象はmacOS 14以上、Apple SiliconまたはIntelです。v0.1.9はad hoc署名で、Developer ID署名およびApple公証はありません。初回起動前にREADMEのインストールパッケージ検証手順を確認してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、DMG内のYUsageをアプリケーションへ移動し、対象クライアントにログインしてYUsageを開き、メニューバーアイコンからAgent管理でクライアントを選び監視を有効にする、というものです。利用量一覧で各周期の残量、リセット時刻、ポイントを確認できます。

## 変更履歴

- 2026-12-24: 初回登録
