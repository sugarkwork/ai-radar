---
name: "GPT with Taste"
genre: "coding-agent"
url: "https://github.com/NB-Corp/gpt-with-taste"
repo: "NB-Corp/gpt-with-taste"
license: "MIT"
stars: 1193
language: "JavaScript"
created: "2026-10-12"
updated: "2026-12-19"
forks: 60
open_issues: 0
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 56
size_kb: 2469
archived: false
flags: ["unverified"]
risk_notes: "比較結果は作者がREADMEで報告した結果であり、独立した再現確認ではない。README記載の対応ツール・モデル、動作結果の一般化は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Ryrenz/status/2132280304542818360"]
fetched_at: "2026-12-26T20:51:37.285186+00:00"
---

# GPT with Taste

## 出来ること

- Codex CLI、Cursor、Claude Code、Grok Buildなど12種のコーディングツール向けに、プロンプトと任意のターンリマインダーフックを提供する。READMEでは、バグ説明時は読み取り専用で対応し、変更時は修正とテストを行うよう促すほか、定型的な完了報告を省く指示を含むと説明している。

## 目的・背景

- READMEによると、GPT-6.3 Astra、GPT-6.2 Sol、GPT-6.2 Astraで調整され、以前のGPT推論モデルとも互換性があるとしている。回答は利用者が書いた言語に従うとの記載がある。

## 依存関係

- ネイティブインストーラーはNode.js 22以上で実行し、実行時のnpm依存関係はないとREADMEに記載。

## 実行条件

- README記載の対象は12種のコーディングツール。Codex CLIの導入にはローカルへのリポジトリ取得が必要で、フックを導入した場合はフックの信頼設定と新しいCodexセッションの開始が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してディレクトリへ移動し、Codex CLIでは `node scripts/install.mjs --hooks` を実行する。プロンプトのみの場合は `node scripts/install.mjs`。Cursorでは `node scripts/install-cursor.mjs`、他の対応ツールでは `node scripts/switch.mjs install <tool> gpt-with-taste --yes` を使う。

## 変更履歴

- 2026-12-26: 初回登録
