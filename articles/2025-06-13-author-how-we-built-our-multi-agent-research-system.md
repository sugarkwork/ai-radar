---
name: "How we built our multi-agent research system"
genre: "article"
url: "https://www.anthropic.com/research/multi-agent-research-system"
published: "2025-06-13"
flags: ["unverified"]
risk_notes: "性能や時間短縮に関する数値はAnthropicによる内部評価・報告であり、独立検証ではない。記事に記載された手法の再現性や、別環境での実用効果は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133885142175261009"]
fetched_at: "2026-12-24T18:26:44.485926+00:00"
---

# How we built our multi-agent research system

## テーマ

- AnthropicのResearch機能を支えるマルチエージェントシステムの設計と、プロトタイプから本番運用に進める際に得た知見。

## 著者の主張

- 記事では、リードエージェントが専門サブエージェントへ調査を分担する構成、複雑度に応じた作業量の調整、ツール選択の指針、並列検索、小規模な評価の早期導入、LLM-as-judgeと人手評価、チェックポイントや本番トレースなどを説明している。著者らは内部評価で特定構成が単一エージェントを上回ったことや、並列化による調査時間短縮を報告しているが、これらはAnthropicの評価・報告として扱う。

## 裏取り・注意点

- Anthropic公式記事に具体的な構成・手順・運用上の知見が記載されているため、記事自体をナレッジ資料として登録。記事の性能数値は独立した実測ではなく、別環境での再現性・効果は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic公式記事「How we built our multi-agent research system」。公開日および技術内容を記事本文で確認。

## 変更履歴

- 2026-12-24: 初回登録
