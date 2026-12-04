---
name: "We Benchmarked Coding Agent Harnesses. Thinking Harder Beat All of Them."
genre: "article"
url: "https://surgehq.ai/blog/benchmarking-coding-agent-harnesses"
published: "2026-11-11"
flags: ["unverified"]
risk_notes: "比較結果はSurge AIによる報告で、Opus 5.5・記事記載の設定・sudo L7のタスク分布に基づく。異なるモデル、作業、予算条件でも同じ効果が得られるかは未確認。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/rseroter/status/2119948149422993779"]
fetched_at: "2026-12-02T14:16:05.103314+00:00"
---

# We Benchmarked Coding Agent Harnesses. Thinking Harder Beat All of Them.

## テーマ

- Claude Codeのコーディングエージェント用ハーネス構成と、モデルのthinking effortを高める設定をベンチマークで比較した記事。

## 著者の主張

- Surge AIは、Opus 5.5を用いてsudo L7の実ソフトウェア開発タスク100件で4つのハーネス構成を比較したと説明する。同社の報告では、vanilla Claude Codeのthinking effortをmediumからxhighにするとスコアが11.3ポイント上昇し、効果があったハーネス追加の上昇は2〜3ポイント。Superpowersは約1.1倍の費用で2.4ポイント、Claude Codeの/goalと/code-reviewの組み合わせは1.8倍の費用で3.3ポイント上昇し、Compound Engineeringは8倍の費用で統計的に明確な改善が確認されなかったとしている。

## 裏取り・注意点

- 記事本文で確認できるのはSurge AI自身の実験条件と報告値。基盤モデルはOpus 5.5で固定し、ハーネス比較はmedium、追加のvanilla比較はxhighのthinking effortで行ったと記載。記事は特定のモデル構成とタスク分布による結果で、読者自身の作業では結果が異なりうると留保し、同一の時間・費用予算での比較やxhighと/goal・/code-reviewの併用は未実施としている。独立した再現結果はこの記事では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Surge AI: We Benchmarked Coding Agent Harnesses. Thinking Harder Beat All of Them.](https://surgehq.ai/blog/benchmarking-coding-agent-harnesses)

## 変更履歴

- 2026-12-04: 初回登録
