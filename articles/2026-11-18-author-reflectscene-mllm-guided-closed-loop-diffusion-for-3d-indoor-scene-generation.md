---
name: "ReflectScene：MLLM-Guided Closed-Loop Diffusion for 3D Indoor Scene Generation"
genre: "article"
url: "https://arxiv.org/html/2611.23845v1"
published: "2026-11-18"
flags: ["unverified"]
risk_notes: "手法と評価値は論文著者の報告であり、独立した再現・実用検証は未確認。論文記載の実装条件は2×RTX 5090 GPUなどで、一般的なゲーム制作環境への適用性やBlenderでの利用手順は確認できない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2124525813441736761"]
fetched_at: "2026-12-27T03:27:33.355387+00:00"
---

# ReflectScene：MLLM-Guided Closed-Loop Diffusion for 3D Indoor Scene Generation

## テーマ

- ReflectSceneは、テキスト条件付き3D室内シーン生成の途中で家具配置を評価し、オブジェクト単位の修正を同じ逆拡散過程へ戻す研究手法。対象は家具レイアウトであり、完成した3D形状やBlender用アセットの配布ではない。

## 著者の主張

- 著者らは、階層的なシーン表現、MLLMによる候補修正の評価を学習した軽量Reward Predictor、修正を後続ステップへ保持するDecision-Conditioned Trajectory-Consistent Diffusionを組み合わせたと説明する。主な修正対象は家具の水平移動とyaw回転。3D-FRONTで既存手法と比較し、寝室・食堂・居間の評価で意味的整合性や機能的一貫性を改善し、生成品質と多様性も競争力を保ったと報告している。これらは論文中の著者報告である。

## 裏取り・注意点

- 論文本文に手法、学習・推論設定、比較表が掲載されているため、本文自体を手順・技術根拠の出典として採用。実装詳細には2×RTX 5090 GPU、3D-FRONT/3D-FUTURE、推論時に50ステップごとに修正を実行する設定などが記載されている。独立再現、実用環境での有効性、Blenderとの直接連携は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- ReflectScene: MLLM-Guided Closed-Loop Diffusion for 3D Indoor Scene Generation（arXiv HTML v1）。論文本文・公開日・実験設定を確認。

## 変更履歴

- 2026-12-27: 初回登録
