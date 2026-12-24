---
name: "Beyond permission prompts: making Claude Code more secure and autonomous"
genre: "article"
url: "https://www.anthropic.com/research/claude-code-sandboxing"
published: "2025-10-20"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2133885142175261009"]
fetched_at: "2026-12-24T18:34:15.794002+00:00"
---

# Beyond permission prompts: making Claude Code more secure and autonomous

## テーマ

- Claude Codeのサンドボックス設計と、権限確認を減らしながらエージェントのアクセス範囲を制限する方法。

## 著者の主張

- Anthropicは、ファイルシステム分離とネットワーク分離を組み合わせる設計を説明している。記事によれば、Claude CodeのbashツールはOSレベルの制約の下で実行され、作業ディレクトリ外のファイル変更や未許可ドメインへの接続を制限できる。開始手順としてClaude Codeで`/sandbox`を実行し、設定ドキュメントを参照するよう案内している。Anthropicは内部利用で権限確認が84%減ったと報告しているが、これは著者による報告であり、独立した実測ではない。

## 裏取り・注意点

- 記事自体が設計と利用手順の一次資料。記事はサンドボックスを安全性向上策として説明する一方、分離境界や設定可能な範囲についての詳細はリンク先の公式ドキュメントに委ねている。記事の効果に関する数値はAnthropicの内部利用についての記述。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic公式記事「Beyond permission prompts: making Claude Code more secure and autonomous」https://www.anthropic.com/research/claude-code-sandboxing

## 変更履歴

- 2026-12-24: 初回登録
