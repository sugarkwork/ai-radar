---
name: "PR Visual Review"
genre: "coding-agent"
url: "https://github.com/vexus2/pr-visual-review"
repo: "vexus2/pr-visual-review"
license: "MIT"
stars: 2
language: "Python"
created: "2026-10-06"
updated: "2026-10-07"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 13
size_kb: 2063
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2124683915323650538"]
fetched_at: "2026-12-27T06:45:43.890635+00:00"
---

# PR Visual Review

## 出来ること

- CodexまたはClaude CodeにPRのレビューを依頼し、変更前後の画面を同じビューポートと状態で確認するためのプラグイン。エージェントが差分から確認画面を選び、両リビジョンを起動してスクリーンショットを取得し、指摘と未確認項目を含むレポートを生成する。出力はスクリーンショット、report.json、report.md、report.html。READMEのデモでは、モバイル表示の横幅超過と画面外に移動したSaveボタンを報告し、バックエンドがないため保存後状態は未確認としている。

## 目的・背景

- コード差分だけでは見つけにくい画面上の変化やレイアウト問題を、変更前後の画面比較で確認する用途。READMEのデモは意図的なモバイル回帰を含む小規模なローカルアプリを使った例で、PR #123は実在するGitHub PRではなく説明用の識別子。READMEは画像上の領域選択をAIが行うと説明している一方、自動ピクセル差分検出は行わないとしている。

## 依存関係

- Git、Python 3.10以上、対象アプリの依存関係、スクリーンショットを出力できるブラウザツールが必要。注釈付きPNGの出力には任意依存のPillowが必要。プラグイン自体はブラウザー接続、Python、対象アプリの実行環境をインストールせず、hooksやMCPサーバーも同梱しない。

## 実行条件

- Codex CLIまたはClaude Codeにプラグインを追加し、新しいセッションで利用する。README記載のWindows動作は未検証。画面幅の既定値はデスクトップ1280×1000、モバイル390×844 CSSピクセルで、モバイル指定は実機やタッチ操作のテストを意味しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codex CLIでは `codex plugin marketplace add vexus2/pr-visual-review`、続けて `codex plugin add pr-visual-review@pr-visual-review-marketplace` を実行し、新しいセッションでプラグインを選んでPRレビューを依頼する。例: `$pr-visual-review Review PR #123 on desktop and mobile (375px).` Claude Codeでは `claude plugin marketplace add vexus2/pr-visual-review`、続けて `claude plugin install pr-visual-review@pr-visual-review-marketplace` を実行し、`/pr-visual-review:pr-visual-review Review PR #123 on desktop and mobile.` を呼び出す。

## 変更履歴

- 2026-12-27: 初回登録
