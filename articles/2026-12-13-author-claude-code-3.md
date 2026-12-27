---
name: "Claude Codeを設定・ハーネス・モデルの3層で捉える"
genre: "coding-agent"
url: "https://x.com/masahirochaen/status/2132024823195095208"
published: "2026-12-13"
flags: ["unverified"]
risk_notes: "投稿者が述べるripgrepによる検索の具体的な挙動や、通常のClaude APIで同等のハーネスを再現しにくいという評価は、確認した公式資料では裏付けられていない。投稿者の見解として扱う。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/masahirochaen/status/2132024823195095208"]
fetched_at: "2026-12-27T02:34:56.479497+00:00"
---

# Claude Codeを設定・ハーネス・モデルの3層で捉える

## テーマ

- Claude Codeを、ユーザーが育てる設定、標準のエージェントハーネス、AIモデルの3層に分けて捉える考え方。

## 著者の主張

- 投稿者は、Claude Codeの強みの一つを標準ハーネスの完成度と評価している。特に、検索語を考え直しながらファイルを探す仕組みを挙げ、Claude APIを直接呼ぶ自作アプリでは同等の仕組みを再現しにくいと述べる。自社ではclaude -pやAgent SDKを使っているとのこと。これらは投稿者の評価・報告であり、独立実測ではない。

## 裏取り・注意点

- Anthropicの公式ドキュメントは、Claude Codeをモデルの周囲でツールを提供し、モデルが見るコンテキストを管理する層、すなわちagentic harnessと説明している。また、検索を含むツール利用、情報を得て次の行動を選ぶループ、CLAUDE.md・Skills・MCP・Hooks等の拡張を案内している。公式のベストプラクティスにはclaude -p（headless mode）を使う手順もある。確認した資料は投稿の3層分類やハーネスの一般説明を支えるが、ripgrepを使った検索の詳細や投稿者の優劣評価までは裏付けない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 投稿本文: https://x.com/masahirochaen/status/2132024823195095208
Anthropic公式「How Claude Code works」: https://code.claude.com/docs/en/how-claude-code-works
Anthropic公式「Claude Code best practices」: https://www.anthropic.com/research/claude-code-best-practices
投稿者本人の記事（X投稿の日付確認）: https://chaen.ai/journal/2026-12-14-claude-code-harness-three-layers-095208/

## 変更履歴

- 2026-12-27: 初回登録
