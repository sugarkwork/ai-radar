---
name: "Claude Code SaaS Studio"
genre: "coding-agent"
url: "https://github.com/evgenii-studitskikh/Claude-Code-SaaS-Studio"
repo: "evgenii-studitskikh/Claude-Code-SaaS-Studio"
stars: 3
forks: 1
open_issues: 0
size_kb: 109
language: "Shell"
created: "2026-06-10"
updated: "2026-06-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/kanta13jp1/status/2134125427585409165"]
fetched_at: "2026-12-22T14:48:42.516215+00:00"
---

# Claude Code SaaS Studio

## 出来ること

- READMEによると、12のエージェントと23のスラッシュコマンドで、SaaSの企画、要件定義、設計、実装、課金、テスト、公開準備を進める。秘密情報のコミット防止、mainへのpush警告、不足する設計文書の検出を行うフックやスクリプトも含むと説明されている。

## 目的・背景

- AIによる開発で設計判断やテストが抜け落ちる問題を抑えるためのテンプレート。選択肢の提示、利用者の決定、下書き、承認という流れを設け、利用者が判断を担う。

## 依存関係

- 導入にはGitとClaude Codeを使用する。READMEの既定スタックはNext.js、TypeScript、Supabase、Stripe、Tailwind CSS、shadcn/ui、Vercel。READMEではスタックを交換可能としている。

## 実行条件

- Claude Codeセッション内で各スキルを明示的に呼び出す。既定の開発工程では利用者が必要なコマンドを選ぶ。READMEの取得範囲にOSやバージョンの最低要件の記載はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- git clone https://github.com/evgenii-studitskikh/Claude-Code-SaaS-Studio my-saas
cd my-saas
claude

Claude Code内で /start を実行する。READMEではプロジェクトの進行段階を判定し、対応するスキルへ案内すると説明している。

## 変更履歴

- 2026-12-22: 初回登録
