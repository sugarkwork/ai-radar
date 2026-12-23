---
name: "When Should Agents Remember? Falsification-Gated Self-Evolution for LLM Agents"
genre: "article"
url: "https://arxiv.org/abs/2611.14326"
published: "2026-11-10"
flags: ["unverified"]
risk_notes: "手法とベンチマーク結果は著者らの報告であり、実用性・再現性は独立検証していない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/N01ennn/status/2122687063115899207"]
fetched_at: "2026-12-23T02:25:14.819706+00:00"
---

# When Should Agents Remember? Falsification-Gated Self-Evolution for LLM Agents

## テーマ

- LLMエージェントが経験から得た教訓を永続メモリへ反映する際、局所的な成功だけを根拠にすると、再利用できない知識や安全性の問題につながり得る課題を扱う。論文はFalsification-Gated Self-Evolution（FGSE）を提案する。

## 著者の主張

- 著者らは、更新候補を前提条件・行動変更・期待効果・検証器を持つ仮説として表し、一時状態で転移、反証、過去の成功例への回帰を評価してから、採用・精緻化・棄却する方式を提示する。arXivの概要には複数のベンチマーク結果が記載されている。これらは著者らの実験報告であり、独立実測ではない。

## 裏取り・注意点

- arXiv掲載の概要によると、FGSEは候補仮説を一時状態で適用し、転移・反証・過去の成功例への回帰を調べ、測定された利得とリスクに基づいて反映可否を決める。ここで確認したのは論文の記載内容であり、Claude Code向けスキル配布物の動作や論文結果の再現性ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ。公開日、概要に記載された手法と著者らの実験結果を確認。

## 変更履歴

- 2026-12-23: 初回登録
