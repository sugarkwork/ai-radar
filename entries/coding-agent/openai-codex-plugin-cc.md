---
name: "Codex plugin for Claude Code"
genre: "coding-agent"
url: "https://github.com/openai/codex-plugin-cc"
repo: "openai/codex-plugin-cc"
flags: ["unverified"]
risk_notes: "記載された手順の実用性と再現性は未確認です。"
stars: 35861
forks: 2523
open_issues: 555
size_kb: 158
language: "JavaScript"
created: "2026-03-30"
updated: "2026-07-08"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/bkdgiffug/status/2121221037379498309"]
fetched_at: "2026-12-11T10:28:03.146933+00:00"
---

# Codex plugin for Claude Code

## 出来ること

- READMEによると、Claude Code内からCodexを使い、通常のコードレビューや、論点を指定できるレビューを実行できます。タスクの委任、バックグラウンドジョブの状態確認・結果取得・キャンセル、Claude CodeのセッションをCodexへ引き継ぐ機能も説明されています。これらはREADMEに記載された機能で、独立した動作確認はしていません。

## 目的・背景

- READMEは、既存のClaude Codeの作業フローからCodexを使い始めたい利用者向けのプラグインと説明しています。

## 依存関係

- READMEでは、Claude Code、Node.js 18.18以降、Codexの利用環境を要件として挙げています。Codexの利用にはChatGPTのFreeを含むサブスクリプションまたはOpenAI APIキーが必要で、利用量はCodexの利用上限に加算されると記載されています。

## 実行条件

- READMEによると、Codexのグローバルな `codex` バイナリを環境にインストールして使います。未ログインの場合は `codex login` を実行する手順が記載されています。セッション引き継ぎにはCodexのセッションインポート対応版が必要で、転送元は `~/.claude/projects` 配下である必要があります。プロジェクト設定はプロジェクトが信頼済みの場合に読み込まれます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：Claude Codeで `/plugin marketplace add openai/codex-plugin-cc` を実行し、続けて `/plugin install codex@openai-codex`、`/reload-plugins`、`/codex:setup` を実行します。Codexが未導入でnpmが利用可能なら、セットアップがインストールを提案する場合があります。自分で導入する場合は `npm install -g @openai/codex` を実行します。簡単な利用例として `/codex:review --background`、`/codex:status`、`/codex:result` が示されています。

## 変更履歴

- 2026-12-11: 初回登録
