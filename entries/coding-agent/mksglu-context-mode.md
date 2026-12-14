---
name: "Context Mode"
genre: "coding-agent"
url: "https://github.com/mksglu/context-mode"
repo: "mksglu/context-mode"
license: "unknown"
stars: 40262
language: "JavaScript"
created: "2026-02-23"
updated: "2026-12-14"
forks: 2723
open_issues: 34
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 70516
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク値や機能効果は独立検証されておらず、実用性・再現性は未確認。自然言語の対応範囲もREADMEの提示内容からは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/Shoumya23/status/2132310339119419476"]
fetched_at: "2026-12-14T22:43:42.294427+00:00"
---

# Context Mode

## 出来ること

- READMEによると、ローカルで動くコーディングエージェント用プラグイン。ツール出力をローカルのSQLiteインデックスに保持し、エージェントが要求した部分を返す設計。著者は、データをマシン内に保持し、インストール後はオフラインで動作すると説明している。

## 目的・背景

- エージェントがファイル読み込み、コマンド実行、ページ取得で得た結果がコンテキストウィンドウを消費する問題に対し、処理結果をローカルに保持し、必要部分だけをコンテキストへ渡すというREADMEの説明。

## 依存関係

- README記載ではNode.js 24.15.0以降が必要。WindowsではGit Bashを使うためGit for Windowsが必要。

## 実行条件

- READMEにはClaude Code、Codex、Gemini CLI、Qwen Code、Pi、OMP、OpenCode、Copilot CLI、Kiro、VS Code、ZCode向けの導入欄がある。WindowsではGit for Windowsが必要と記載。対応する自然言語は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCodex向け例：`codex plugin marketplace add mksglu/context-mode`、`codex plugin add context-mode@context-mode` を実行し、プラグインのフックを信頼する。続いて `npm i -g context-mode` と `context-mode setup --agents codex` を実行する。これはREADME掲載手順であり、実行・動作確認はしていない。

## 変更履歴

- 2026-12-14: 初回登録
