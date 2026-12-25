---
name: "CCManager"
genre: "coding-agent"
url: "https://github.com/kbwo/ccmanager"
repo: "kbwo/ccmanager"
license: "MIT"
stars: 1295
language: "TypeScript"
created: "2025-06-07"
updated: "2026-12-03"
forks: 98
open_issues: 9
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 20
size_kb: 2288
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136423711637160032"]
fetched_at: "2026-12-25T23:34:58.602350+00:00"
---

# CCManager

## 出来ること

- Claude Code、Gemini CLI、Codex CLI、Cursor Agent、Copilot CLI、Cline CLI、OpenCode、Kimi CLIなどのAIコーディングアシスタントを、複数のGitリポジトリやworktreeにまたがって管理するCLI。複数セッションの並列実行、セッション状態（busy／waiting／idle）の表示、worktreeの作成・統合・削除、終了・クラッシュ後のセッション復元に対応するとREADMEに記載。

## 目的・背景

- READMEによると、tmuxに依存せず複数のコーディングアシスタントのセッションを管理し、メニュー上で各セッションの状態を確認できるようにするツール。

## 依存関係

- グローバルインストール例は `npm install -g ccmanager`。ローカル開発例は `npm install`、`bun run build`、`npm start`。各AIアシスタント本体は別途インストールが必要で、対応コマンドとして `claude`、`gemini`、`codex` などをREADMEに掲載。

## 実行条件

- Node.js/npmを使うインストール・実行例がREADMEにある。`npx ccmanager`での実行例も掲載。対応OSや必要なNode.jsのバージョンは提示されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `npm install -g ccmanager` でインストールし、`ccmanager` を実行する。インストールせず試す場合は `npx ccmanager`。

## 変更履歴

- 2026-12-25: 初回登録
