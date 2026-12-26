---
name: "SearchEvo: Harness Evolution via Recursive Self-Improvement"
genre: "eval"
url: "https://arxiv.org/abs/2612.15230"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "評価結果は論文著者による報告であり、独立した再現・実測は確認していない。投稿に記載されたプロジェクトページは今回取得できず、論文とは別にその内容を確認していない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132462534263288062"]
fetched_at: "2026-12-26T17:07:51.220572+00:00"
---

# SearchEvo: Harness Evolution via Recursive Self-Improvement

## テーマ

- 検索エージェントの性能をモデル重みだけでなく実行ハーネスの設計から改善する手法 SearchEvo を提案する論文。

## 著者の主張

- 論文では、評価用の3層（sandbox、zero-cache gateway、judge）と、改善対象の4層（retrieval tools、evidence memory、loop control、research planning）に分け、practice tasks上で診断・単一層の編集・3状態の受理判定を行う構成を説明している。DeepSeek-V4.1-Flash-1017、Qwen3.8-27B、Qwen3.5-9Bを用いた評価で、DRACOのスコア改善、ツール呼び出し削減、コスト低下などを報告している。これらの数値は著者らの評価結果である。

## 裏取り・注意点

- arXivの論文要旨で手法の構成と評価対象を確認した。評価の独立再現は確認していない。投稿に併記されたプロジェクトページは取得できず、その内容は確認対象に含めていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・要旨・公開日：[arXiv:2612.15230](https://arxiv.org/abs/2612.15230)

## 変更履歴

- 2026-12-26: 初回登録
