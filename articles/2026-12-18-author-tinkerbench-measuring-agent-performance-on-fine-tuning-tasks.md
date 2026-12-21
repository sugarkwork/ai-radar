---
name: "TinkerBench: Measuring Agent Performance on Fine-Tuning Tasks"
genre: "article"
url: "https://thinkingmachines.ai/news/tinkerbench/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "元投稿のTinkerBench-AAスコア（GPT-6.3 Astra 30.5、Fable 5.2 27.2、Gemini 4 Neon 23.4）は、確認した公式記事のスコア（31.4、28.7、24.2）と一致しない。公式記事は別途、最良エージェントがタスク上で推論コストを大幅に下げたと説明するが、元投稿の「1/25」「品質25点向上」や開源重みエージェントの40%で品質低下という数値は、確認した記事本文では裏付けられなかった。記事の評価結果は著者による報告であり、独立実測・実用再現は未確認。"
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/TiagerBao/status/2134599031804633360"]
fetched_at: "2026-12-21T01:54:50.020800+00:00"
---

# TinkerBench: Measuring Agent Performance on Fine-Tuning Tasks

## テーマ

- Tinker上でエージェントがモデルを一連の工程で微調整する能力を測るベンチマーク。公式記事では20タスクを用い、微調整後のモデル性能と推論コストを評価すると説明している。

## 著者の主張

- Thinking Machines Labは、エージェントが基盤モデル選択、学習データ準備、評価の構築、学習、チェックポイント提出を行い、隠し評価セットで性能とコストを採点すると説明する。SVG再構成タスクの例では、画像とSVGの組を使って学習し、評価結果を見ながらデータ構成や学習を調整し、最終チェックポイントを提出する流れが示されている。記事掲載の結果・効果は著者の報告である。

## 裏取り・注意点

- 公式記事の掲載スコアはGPT-6.3 Astra 31.4、Fable 5.2 28.7、Gemini 4 Neon 24.2で、投稿記載の数値とは異なる。記事は20タスクの平均Pareto lift等を報告し、タスクごとの予算実験も説明するが、投稿にある40%の品質低下という主張は確認できなかった。評価手法の説明と記事内の報告は確認済み。記事の結果を独立に再現したものではなく、実用上の再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Thinking Machines Lab公式記事「TinkerBench: Measuring Agent Performance on Fine-Tuning Tasks」 https://thinkingmachines.ai/news/tinkerbench/

## 変更履歴

- 2026-12-21: 初回登録
