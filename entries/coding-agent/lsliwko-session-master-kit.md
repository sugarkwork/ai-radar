---
name: "Session Master Kit"
genre: "coding-agent"
url: "https://github.com/lsliwko/session-master-kit"
repo: "lsliwko/session-master-kit"
license: "MIT"
stars: 16
language: "Python"
created: "2026-12-03"
updated: "2026-12-26"
forks: 2
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 24598
archived: false
flags: ["unverified"]
risk_notes: "READMEの掲載範囲が途中で切れており、投稿にある1,409件・518サブエージェントの計測値やトークン削減率はこの資料では確認できません。投稿者による測定主張として扱い、独立検証済みとはしません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TiagerBao/status/2136989235626586281"]
fetched_at: "2026-12-27T01:02:19.966611+00:00"
---

# Session Master Kit

## 出来ること

- 複数のAIコーディングセッションを同じリポジトリ上で調整し、タスク、質問、メッセージ、引き継ぎメモ、トークン使用量をプロジェクト内のファイルに保存します。マスターセッションがサブエージェント向けの作業概要を作成し、結果を確認してタスクを完了します。READMEはローカルSQLiteインデックスによる文書・コード検索、利用状況の集計、ローカルダッシュボードも案内しています。

## 目的・背景

- READMEによると、共有状態がない複数セッションでは編集の重複や、コンテキスト圧縮後の決定事項の喪失が起きるため、チャット履歴に依存せずプロジェクト内のファイルを共通状態として使います。

## 依存関係

- READMEには依存関係なしと記載されています。

## 実行条件

- READMEのバッジではPython 3.12以上、macOS・Linux・Windows対応とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 信頼できる対象プロジェクトで実行するようREADMEに注意があります。`git clone https://github.com/lsliwko/session-master-kit.git` の後、`python3 -I session-master-kit/session-master-kit/installer.py setup /path/to/project` を実行します。インストーラーは変更対象のファイルとフック設定を表示し、既定では承認を求めます。

## 変更履歴

- 2026-12-27: 初回登録
