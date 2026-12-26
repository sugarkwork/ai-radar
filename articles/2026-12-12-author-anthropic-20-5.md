---
name: "Anthropicのエージェント構築記事20本を5章に整理したガイド"
genre: "article"
url: "https://x.com/EdgeFillAI/status/2131841774012477949/video/1"
published: "2026-12-12"
flags: ["unverified"]
risk_notes: "Xの投稿ページを直接取得できず、投稿本文と公開日は検索結果で確認。投稿内の図版と20本すべてのリンク先は個別には確認していない。150,000から2,000トークンへの削減値はAnthropic記事中の例示であり、一般的な実測値としては確認していない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/sumika45379/status/2132622920585466020"]
fetched_at: "2026-12-26T12:42:52.207179+00:00"
---

# Anthropicのエージェント構築記事20本を5章に整理したガイド

## テーマ

- Anthropicのエンジニアリング記事20本を5章に整理したリンクガイド。エージェントの基本パターン、ツールとMCP、長時間実行のハーネス、評価、安全、大規模開発事例を扱う。

## 著者の主張

- 投稿者は、公式記事を流れに沿って読める一覧として紹介し、最初に読む候補として「Building effective agents」「Effective context engineering for AI agents」「Code execution with MCP」の3本を推薦している。MCPツールをコード経由で呼ぶ例について、トークン数が150,000から2,000に減ったと述べている。

## 裏取り・注意点

- Anthropicの「Building effective agents」は、事前に定めたコード経路でLLMとツールを組み合わせるワークフローと、LLMが処理やツール利用を動的に決めるエージェントを区別し、複数の構成パターンを説明している。「Code execution with MCP」には、TypeScriptのツールラッパー例と、必要な定義だけを読み込み実行環境で結果を処理する手順がある。同記事の150,000から2,000トークンという数値は記事内の説明例であり、独立実測ではない。投稿の20本すべてのリンク先と図版は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象投稿: https://x.com/EdgeFillAI/status/2131841774012477949/video/1
Anthropic, “Building effective AI agents”: https://www.anthropic.com/research/building-effective-agents
Anthropic, “Code execution with MCP: Building more efficient agents”: https://www.anthropic.com/research/code-execution-with-mcp

## 変更履歴

- 2026-12-26: 初回登録
