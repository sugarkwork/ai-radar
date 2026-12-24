---
name: "Prompt Stability in Code LLMs: Measuring Sensitivity across Emotion- and Personality-Driven Variations"
genre: "article"
url: "https://arxiv.org/abs/2509.13680"
published: "2025-09-17"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2133899025606934877"]
fetched_at: "2026-12-24T05:33:16.976162+00:00"
---

# Prompt Stability in Code LLMs: Measuring Sensitivity across Emotion- and Personality-Driven Variations

## テーマ

- コード生成LLMが、意味的に同等でも感情や伝え方の異なるプロンプトで出力を変える度合いを評価する手法 PromptSE と PromptSELight、および安定性指標 AUC-E を提案する論文。

## 著者の主張

- 著者らは、感情・性格テンプレートと摂動距離を用いてプロンプト変種を生成し、モデルが確率情報を返せる場合は連続スコアの PromptSE、利用できない場合は合格率ベースの PromptSELight で評価する手順を記載している。論文では HumanEval の14モデルを評価し、性能と安定性は異なる評価軸として振る舞うなどの結果を報告している。これらの効果・実験結果は著者らの報告であり、独立検証済みではない。

## 裏取り・注意点

- arXiv掲載の論文本文に、変種生成のテンプレート設計、意味・インターフェース制約、評価アルゴリズム、集約方法の具体的な記述がある。論文内の手順を知識記事として掲載する。実装の再現性や実用上の効果は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文および公開日: https://arxiv.org/abs/2509.13680

## 変更履歴

- 2026-12-24: 初回登録
