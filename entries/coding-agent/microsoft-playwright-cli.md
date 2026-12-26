---
name: "Playwright CLI with Skills"
genre: "coding-agent"
url: "https://github.com/microsoft/playwright-cli"
repo: "microsoft/playwright-cli"
license: "Apache-2.0"
stars: 16217
language: "TypeScript"
created: "2020-06-19"
updated: "2026-12-21"
forks: 1028
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 46
size_kb: 1286
archived: false
flags: ["unverified"]
risk_notes: "投稿が示す「10ステップでMCP約11.4万トークン、CLI約2.7万トークン」という比較値は、READMEでは確認できません。投稿の具体的な測定条件・再現性も不明です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2132845131128860729"]
fetched_at: "2026-12-26T08:30:43.556981+00:00"
---

# Playwright CLI with Skills

## 出来ること

- ブラウザーの起動・移動、クリックや入力、ページスナップショット取得、要素検索、JavaScript評価、スクリーンショットなどをCLIコマンドで実行できます。READMEは、ページ情報をモデル文脈へ強制的に読み込まないことをトークン効率上の特徴として説明しています。

## 目的・背景

- READMEによると、CLIとSkillsは大きなツールスキーマや冗長なアクセシビリティツリーの読み込みを避け、必要なコマンドで操作するため、限られた文脈長を使うコーディングエージェントに向くとされています。MCPは、永続状態や詳細なページ構造の調査を重視する用途に引き続き適すると説明されています。投稿のトークン比較値はREADMEから確認できません。

## 依存関係

- Node.js 20以上が必要です。Claude Code、GitHub Copilot、または他のコーディングエージェントを利用します。

## 実行条件

- README記載の導入方法は `npm install -g @playwright/cli@latest` です。Skillsは `playwright-cli install --skills` で `.agents/skills` に導入でき、Claude Code向けには `playwright-cli install --skills=claude` を使います。ブラウザーは既定でヘッドレスです。セッション中はCookieとストレージ状態が保持され、既定ではブラウザー終了時に失われます。`--persistent` を付けるとプロファイルをディスクに保存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20以上の環境で `npm install -g @playwright/cli@latest` を実行し、続けて `playwright-cli install --skills` を実行します。利用可能な操作は `playwright-cli --help` で確認できます。

## 変更履歴

- 2026-12-26: 初回登録
