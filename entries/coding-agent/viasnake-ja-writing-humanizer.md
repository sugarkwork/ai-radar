---
name: "ja-writing-humanizer"
genre: "coding-agent"
url: "https://github.com/viasnake/ja-writing-humanizer"
repo: "viasnake/ja-writing-humanizer"
license: "MIT"
stars: 0
language: "unknown"
created: "2026-04-20"
updated: "2026-06-17"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 29
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/0xGky/status/2136967041664102807"]
fetched_at: "2026-12-27T00:52:57.826388+00:00"
---

# ja-writing-humanizer

## 出来ること

- READMEによると、日本語を主対象に、英語や日英混在文書も推敲するAgent Skill。記事、レポート、説明文、社内メモ、メール、お知らせ、商品説明、SNS投稿などを対象に、冗長さ、曖昧さ、表記ゆれ、翻訳調、宣伝調などを見直す。意味・事実・文体を保つことを目的としているが、効果は独立検証されていない。

## 目的・背景

- READMEは、文章の「整いすぎ」「抽象的で薄い」「同じ言い方の反復」「宣伝調」「翻訳調」などを局所修正中心に整える用途を挙げる。単一の兆候でAI生成と断定せず、検出器スコアにも依存しない方針を説明している。

## 依存関係

- README記載のインストール方法は GitHub CLI v2.90.0以降、または npx skills。ほかのAgent Skills対応ホストでは `skills/ja-writing-humanizer/SKILL.md` を読み込めるとしている。実行時の追加依存関係はREADMEに記載なし。

## 実行条件

- Agent Skills対応ホストで利用する。READMEにはCodex向けのインストール例がある。利用可能なモデルやホストごとの互換条件の詳細はREADMEに記載なし。

対応言語: 推敲対象は日本語を主対象とし、英語および日英混在文書も対象とREADMEに記載。（出典: https://github.com/viasnake/ja-writing-humanizer）
日本語対応: 日本語文書の推敲を主対象とする。（出典: https://github.com/viasnake/ja-writing-humanizer）

## 最短手順

- README記載の例: `gh skill install viasnake/ja-humanizer ja-writing-humanizer --agent codex`（GitHub CLI v2.90.0以降）。利用時は `Use $ja-writing-humanizer to ...` の形で対象の文章と推敲指示を渡す。

## 変更履歴

- 2026-12-27: 初回登録
