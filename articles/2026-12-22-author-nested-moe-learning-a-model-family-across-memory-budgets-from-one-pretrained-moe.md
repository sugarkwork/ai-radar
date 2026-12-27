---
name: "Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE"
genre: "article"
url: "https://arxiv.org/abs/2612.37744"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "評価値と手法の効果は論文著者の報告で、ここでは独立に再現・検証していない。Stage 2は決定的検証器に依存し、オープンエンドのプロンプトでは通常の共同蒸留に戻ると論文は説明している。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2136773269835440637"]
fetched_at: "2026-12-27T03:05:04.763627+00:00"
---

# Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE

## テーマ

- 事前学習済みMixture-of-Experts（MoE）を、複数のGPUメモリ予算に合わせて入れ子型のサブモデルへ適応する手法Nested-MoEを扱う研究論文。

## 著者の主張

- 著者らは、(1) 各層の専門家（expert）を再較正しながら順序付けし、推論終了位置での出力保持も考慮して削除順を決める段階と、(2) 固定した教師モデルの応答を使って異なる予算のサブモデルを共同蒸留し、小さいモデルの回答が検証を通った場合に大きい側の重複専門家への直接重み勾配をマスクする段階を提示している。論文では7つのマルチモーダルMoEバックボーンと9ベンチマークで評価し、半分の専門家数で教師の平均スコアの93.0〜98.4%を保持したと報告している。これらは論文内の著者報告である。

## 裏取り・注意点

- arXiv本文に手法（第3節）、実験設定と比較（第4節）、補足実装詳細（付録）が掲載されている。本文の公開日はarXivの記録で2026-12-22。著者らはStage 2が決定的検証器に依存し、オープンエンドのプロンプトには通常の共同蒸留へフォールバックすると記載している。掲載した評価結果の独立再現は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文（arXiv HTML）: https://arxiv.org/html/2612.37744v1
arXiv書誌ページ: https://arxiv.org/abs/2612.37744

## 変更履歴

- 2026-12-27: 初回登録
