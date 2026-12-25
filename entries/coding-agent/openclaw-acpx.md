---
name: "acpx"
genre: "coding-agent"
url: "https://github.com/openclaw/acpx"
flags: ["unverified"]
risk_notes: "元投稿の月額10,000ドル削減、10エージェントチームによる完全自律運用、OpenAI技術者による公開という主張は添付READMEでは確認できない。CLIと実行時インターフェースは変更される可能性がある。"
repo: "openclaw/acpx"
stars: 3570
forks: 394
open_issues: 12
size_kb: 21803
language: "TypeScript"
created: "2026-02-17"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/0xMovez/status/2136121766472827077"]
fetched_at: "2026-12-25T02:09:04.586763+00:00"
---

# acpx

## 出来ること

- ACP対応エージェントに対して、永続セッション、単発実行、権限管理、機械可読な出力を共通CLIで扱う。Codex、Claude Code、Gemini CLIなどの起動プロファイルが掲載されている。

## 目的・背景

- エージェントやオーケストレーター、開発者が、端末の対話画面に依存せずACP経由でコーディングエージェントを操作するためのクライアント。

## 依存関係

- Node.js 22.13以上が必要。使用するコーディングエージェントをインストールし、認証する。アダプター固有の前提条件はREADMEからリンクされた各ガイドを参照。

## 実行条件

- セッションは現在のリポジトリに紐付き、CLIの呼び出しをまたいで保持される。READMEではpre-1.0とされ、CLIと実行時インターフェースは変更され得る。OS要件は添付READMEの範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsの要件を満たし、利用するエージェントをインストールして認証する。`npm install -g acpx@latest` で導入後、対象リポジトリで `acpx codex sessions new` を実行し、`acpx codex "find the slowest test and explain why"` で指示する。グローバル導入を避ける場合は `npx acpx@latest` を使える。

## 変更履歴

- 2026-12-25: 初回登録
