---
name: "vibe-bill"
genre: "coding-agent"
url: "https://github.com/globalmpc/vibe-bill"
repo: "globalmpc/vibe-bill"
stars: 64
forks: 1
open_issues: 0
size_kb: 1482
language: "TypeScript"
created: "2026-11-12"
updated: "2026-11-20"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2123740803851780413"]
fetched_at: "2026-12-25T21:38:11.796285+00:00"
---

# vibe-bill

## 出来ること

- Claude Codeで `/vibe-bill` を実行し、指定したユーザー数ごとの月額費用を推定します。費用を増やすコード上の要因を挙げ、各ユーザー数の推定額を含むレポートと、既定では10,000ユーザー分の共有用レシート画像を出力します。

## 目的・背景

- AIを使って開発したアプリについて、実利用時の運用費用の目安を把握するためのClaude Codeスキルです。READMEは結果を請求額ではなく推定と説明し、実トラフィック、割引、無料クレジットは不明としています。

## 依存関係

- Claude Codeが必要です。READMEの推奨インストール手順ではNode.js 22以降が必要とされています。手動インストールについては、スキル自体の実行にNode.js 20で足りると記載されています。

## 実行条件

- アプリのフォルダーをClaude Codeで開き、`/vibe-bill` を実行します。最大4つの質問に回答でき、回答を省略した項目は仮定として扱われレポートに示されます。質問を省略する場合は `/vibe-bill --no-questions` を使えます。READMEによると、AIモデル価格の更新時にはOpenRouterの公開価格一覧を取得し、既知でないサービスの価格確認にはウェブ検索を使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. アプリのフォルダーで `npx skills add globalmpc/vibe-bill` を実行し、インストール先にClaude Codeを選択します。
2. Claude Codeでアプリのフォルダーを開き、`/vibe-bill` を実行します。
3. 必要に応じて質問に回答し、`.vibe-bill/out/receipt.png` と `.vibe-bill/out/report.md` を確認します。READMEには、コードをClaudeが読み取り、出力先としてプロジェクト内に `.vibe-bill/` を作成すると記載されています。

## 変更履歴

- 2026-12-25: 初回登録
