---
name: "AnyGarment: Physics-Grounded Dynamics for Arbitrary 3D Garments via UV Diffusion Transformers"
genre: "3d-motion"
url: "https://arxiv.org/abs/2609.18510"
published: "2026-09-16"
flags: ["unverified"]
risk_notes: "論文の手法・評価結果は著者らの報告であり、独立した実用性や再現性は未確認。論文は衝突回避やエネルギー保存などの物理制約を明示的には強制せず、非現実的な変形が生じる場合があると述べている。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133238226672554122"]
fetched_at: "2026-12-25T20:13:27.526858+00:00"
---

# AnyGarment: Physics-Grounded Dynamics for Arbitrary 3D Garments via UV Diffusion Transformers

## テーマ

- 任意の衣服デザインについて、動作中の人体モデルに合わせた3D衣服の変形を予測する研究。

## 著者の主張

- 著者らは、標準ポーズの人体に位置合わせした衣服の三角形メッシュをUV空間の位置マップとして表し、2D diffusion transformerで変位を予測する手法を提案している。人体形状、動作、布の物理パラメータを条件に含め、出力は確率的で、同じ条件でも異なる変形を生成し得ると説明する。合成シミュレーションと複数視点で取得されたベンチマークで評価したと報告している。

## 裏取り・注意点

- 以上は論文に記載された手法と著者らの評価報告。独立実測や実運用での再現性は確認していない。著者らは、学習時に衝突回避やエネルギー保存などの物理制約を明示的に課しておらず、場合によっては不自然な変形が生じ得ると記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・要旨・版情報: https://arxiv.org/abs/2609.18510

## 変更履歴

- 2026-12-25: 初回登録
