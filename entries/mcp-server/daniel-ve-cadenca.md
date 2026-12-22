---
name: "Cadenca"
genre: "mcp-server"
url: "https://github.com/Daniel-Ve/cadenca"
repo: "Daniel-Ve/cadenca"
stars: 52
forks: 0
open_issues: 0
size_kb: 1385
language: "TypeScript"
created: "2026-12-21"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 15
commits_90d: 15
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135187885209084040"]
fetched_at: "2026-12-22T04:03:53.397543+00:00"
---

# Cadenca

## 出来ること

- 公式READMEによると、タスク、ボード、スプリント、デザイン画面、会議、レポートを扱うプロジェクト作業空間。Claude Code、Cursor、VS Code、Claude DesktopなどのMCPクライアントからエージェントを接続でき、ブラウザーのコンソールで操作を確認できる。READMEは53個のMCPツール、エージェント操作の承認・保留・取り消し機能を記載している。

## 目的・背景

- 人とAIエージェントが同じプロジェクト作業空間を使い、エージェントの操作を人が承認・保留・取り消しできるようにする、とREADMEは説明している。これらの機能の実用性や安全性は独立に検証していない。

## 依存関係

- READMEの記載では、Node.js 22.13以上が必要。組み込みのnode:sqliteを使い、ほかにインストールまたは起動が必要なものはないとしている。

## 実行条件

- ローカル実行ではSQLiteファイルを使用し、データ保存先は既定で~/.cadenca/cadenca.db。CADENCA_HOMEで保存先を変更できるとREADMEにある。ホスト版も提供されると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.13以上の環境で `npx cadenca-mcp` を実行して起動する。初回はデモチームのデータが作成され、空の状態で始める場合は `npx cadenca-mcp --empty` を使う。続けて `npx cadenca-mcp connect` を実行すると、AIクライアント用のトークンと設定が作成される。Claude Codeでは `npx cadenca-mcp connect --install claude-code` による設定方法もREADMEに記載されている。

## 変更履歴

- 2026-12-22: 初回登録
