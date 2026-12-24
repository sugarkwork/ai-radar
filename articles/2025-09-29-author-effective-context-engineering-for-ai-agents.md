---
name: "Effective context engineering for AI agents"
genre: "article"
url: "https://www.anthropic.com/research/effective-context-engineering-for-ai-agents"
published: "2025-09-29"
flags: ["unverified"]
risk_notes: "記載された手法や効果はAnthropicの記事内で説明されている内容で、ここでは独立した実機検証をしていない。利用環境での実用性・再現性は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133885142175261009"]
fetched_at: "2026-12-24T18:26:42.214238+00:00"
---

# Effective context engineering for AI agents

## テーマ

- AIエージェントで推論の各段階に渡す情報を選び、限られたコンテキストを管理するための設計方針。プロンプト、ツール、例、履歴、実行時の情報検索を扱う。

## 著者の主張

- AnthropicのApplied AI teamは、システムプロンプトを明確にし、XMLタグやMarkdown見出しで区分すること、ツールの機能重複を抑えて入出力を明瞭にすること、多様で代表的な例を選ぶことを推奨している。実行時検索では、参照情報を保持して必要なデータを段階的に読み込む方法を説明。長時間タスク向けには、会話の要約によるcompaction、コンテキスト外に保存する構造化メモ、サブエージェントへの作業分担を挙げ、タスクに応じて選ぶとしている。

## 裏取り・注意点

- 記事自体が著者による技術解説と手順の一次資料。上記の推奨事項および効果の説明はAnthropicの記述であり、独立実測の結果ではない。ランタイム探索は事前取得より遅くなりうること、適切なツールや誘導がない場合に探索が非効率になることも記事内で述べられている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Anthropic: Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)

## 変更履歴

- 2026-12-24: 初回登録
