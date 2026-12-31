---
name: "X Archive Parser"
genre: "other"
url: "https://github.com/Lapius7/x-archive-parser"
repo: "Lapius7/x-archive-parser"
license: "MIT"
stars: 0
language: "TypeScript"
created: "2026-10-12"
updated: "2026-12-29"
forks: 0
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 22
size_kb: 244
archived: false
flags: ["unverified"]
risk_notes: "投稿ではClaudeに過去の投稿を分析させる用途が述べられているが、READMEで確認できるのはエージェントやgrepが検索しやすい形式への変換とCLIの検索・要約機能であり、Claudeとの直接連携は確認できない。READMEの提示範囲に利用可能なNode.js・依存関係・ライセンスの記述はあるが、OS、README表示言語以外の機能上の対応言語、依存関係の詳細、MITライセンスの利用条件は未確認。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Karloeb0/status/2137930390555754929"]
fetched_at: "2026-12-31T20:05:55.210453+00:00"
---

# X Archive Parser

## 出来ること

- Xのデータアーカイブを月ごとのMarkdown・JSONL・CSVに変換するCLI。変換後の投稿を検索・要約できる。READMEは、出力がcoding agentやgrepで検索しやすい構成だと説明している。

## 目的・背景

- Xアーカイブ内の投稿を検索・整理し、後から参照できる形式にする。READMEによると、処理はオフラインで実行される。

## 依存関係

- README記載の実行時依存は `@clack/prompts` と `picocolors`。Node.js 20以降が必要。

## 実行条件

- Node.js 20以降。Xから取得したZIPまたは展開済みフォルダーを入力する。必須入力は `data/tweets*.js`。ユーザー名取得には `data/account.js`、いいねの出力には `data/like.js` が使われる。READMEはOS要件を特定していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Xの設定からデータアーカイブを申請してダウンロードする。
2. `pnpm add -g @lapius/x-archive-parser` または `npm i -g @lapius/x-archive-parser` で導入する。
3. `x-archive-parser archive.zip` を実行する。対話形式で変換する場合は引数なしで `x-archive-parser` を起動する。
4. 生成先を確認し、`x-archive-parser search "ramen" ./x-posts` のように検索する。

## 変更履歴

- 2026-12-31: 初回登録
