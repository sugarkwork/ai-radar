---
name: "Building always-on agents: agentic AI architecture"
genre: "article"
url: "https://claude.com/resources/articles/building-always-on-agents"
published: "2026-11-13"
flags: ["unverified"]
risk_notes: "記事に記載された設計上の推奨・説明であり、個別の実装での有効性や再現性は未確認。"
type: "article"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/tetumemo/status/2122084453988401389"]
fetched_at: "2026-12-19T22:12:22.627158+00:00"
---

# Building always-on agents: agentic AI architecture

## テーマ

- 常時稼働エージェントを、短い実行（run）と長い休止を繰り返す仕組みとして設計するための技術解説。Anthropicはイベント受信箱、タイマー、メモリ、権限、送信箱の5要素と、それらの連携を説明している。

## 著者の主張

- 記事は、イベント受信箱を永続化し、重複排除や単一ワーカーでイベントを処理する構成、期限到来したタイマーをイベント受信箱へ送る処理、実行間で必要な情報を保持するメモリ、ツール呼び出しを許可・拒否・承認待ちにする権限設計、結果を送信箱から配信する構成を推奨・解説する。これらはAnthropicによる説明と推奨であり、独立した実測結果ではない。

## 裏取り・注意点

- 公式記事本文で確認。記事は独自構築例とClaude Managed Agentsの説明を含むが、ここで掲載する対象は記事そのもの。実装条件に応じた設計の適合性や、各推奨の実用上の効果は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic, “Building always-on agents: agentic AI architecture” — https://claude.com/resources/articles/building-always-on-agents

## 変更履歴

- 2026-12-19: 初回登録
