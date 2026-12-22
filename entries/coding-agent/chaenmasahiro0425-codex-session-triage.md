---
name: "Codex Session Triage"
genre: "coding-agent"
url: "https://github.com/chaenmasahiro0425/codex-session-triage"
repo: "chaenmasahiro0425/codex-session-triage"
license: "MIT"
stars: 3
language: "Shell"
created: "2026-12-19"
updated: "2026-12-19"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 1432
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/masahirochaen/status/2134248189012435218"]
fetched_at: "2026-12-21T22:45:54.452805+00:00"
---

# Codex Session Triage

## 出来ること

- Codexデスクトップの会話名に状態・分類・件名を付け、会話の整理候補をプレビューできます。選択した会話の改名や、既存のサイドバーセクションへの移動を依頼できます。READMEでは、判断待ち、送信待ち、確認中、作業中、完了の5種類の印を案内しています。

## 目的・背景

- 会話一覧から、自分の判断や送信が必要な会話を見分けやすくするための非公式スキルです。READMEは、最初に候補をプレビューし、指定した会話だけを変更する使い方を説明しています。

## 依存関係

- Codexデスクトップで会話の一覧・読み取り・改名が使える環境が対象です。必要なアプリ管理ツールがない場合は、取得できた情報からの提案に留まるとREADMEに記載されています。CLIだけの環境は動作対象として想定されていません。

## 実行条件

- READMEの導入例はMac向けで、Gitでリポジトリを取得して `sh install.sh` を実行し、スキルを `~/.agents/skills/codex-session-triage/` にコピーします。同名フォルダがある場合はインストーラーが停止し、定期実行は登録しません。会話の判定時には直近のやり取りがCodexのモデルに渡されます。

対応言語: READMEは日本語と英語の依頼例を掲載しています。対応言語の完全な一覧はREADMEに記載されていません。（出典: https://github.com/chaenmasahiro0425/codex-session-triage）
日本語対応: 日本語の依頼例がREADMEにあり、日本語での利用例を確認できます。対応範囲の網羅的な説明はありません。（出典: https://github.com/chaenmasahiro0425/codex-session-triage）

## 最短手順

- READMEの手順に従い、Macのターミナルでリポジトリをcloneして `sh install.sh` を実行します。Codexデスクトップで新しいチャットを開き、`$codex-session-triage` に続けて「直近10件をプレビュー。」などと依頼します。候補を適用する場合は対象の会話を指定して改名を依頼します。READMEには15分ごとの整理を依頼する例もありますが、頻度や実行可否は環境によって異なり、Codexの利用枠を消費すると説明されています。

## 変更履歴

- 2026-12-22: 初回登録
