---
name: "book-to-skill"
genre: "agent-framework"
url: "https://github.com/virgiliojr94/book-to-skill"
repo: "virgiliojr94/book-to-skill"
license: "MIT"
stars: 40736
language: "Python"
created: "2026-05-01"
updated: "2026-12-20"
forks: 4387
open_issues: 39
commits_30d: 79
commit_cadence: "daily"
commits_90d: 100
size_kb: 3403
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RoundtableSpace/status/2122679900544827639"]
fetched_at: "2026-12-23T02:09:58.049823+00:00"
---

# book-to-skill

## 出来ること

- 技術書、文書フォルダー、複数の資料を、章ごとのファイルや用語集、パターン集などを含むエージェントスキルにまとめる。READMEは GitHub Copilot CLI、Amp、Claude Code、Codex、Hermes Agent、OpenCode、OpenClawでの利用を挙げています。READMEによると、回答精度はまだ測定されていません。

## 目的・背景

- 技術書や文書の知識を構造化し、利用時に必要な章をエージェントが読み込めるようにすることを目的としています。READMEは、文書全体を毎回コンテキストに入れる方式に比べ、変換時に構造化コストを一度払う設計を説明しています。トークン削減の比較値は一方の入力規模を推定した比率であり、実測値ではないとREADMEに記載されています。

## 依存関係

- READMEの提示範囲では、依存パッケージや必要な外部サービスの詳細は確認できません。

## 実行条件

- READMEには、ローカルファイルの変換とMCP経由の検索・読み込みという二つの入口が記載されています。ローカル入力例は `/book-to-skill ./my-book.pdf`、検索例は `/book-to-skill search "Pro Git"` です。対応する入力形式としてPDF、EPUB、DOCX、MarkdownなどがREADMEに挙げられています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- エージェントで `/book-to-skill <path|folder|glob> [skill-name]` にローカルのファイル、フォルダー、globを指定します。リモート資料をMCPで探す場合は `/book-to-skill search "<title, author, ISBN, or DOI>"` を使います。変換後のスキルは通常 `~/.agents/skills/<slug>/` に作成されるとREADMEは説明しています。

## 変更履歴

- 2026-12-23: 初回登録
