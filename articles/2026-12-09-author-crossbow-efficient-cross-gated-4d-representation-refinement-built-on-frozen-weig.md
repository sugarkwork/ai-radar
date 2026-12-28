---
name: "CROSSBOW: Efficient Cross-gated 4D Representation Refinement Built On Frozen Weights for High-Resolution Reconstruction"
genre: "article"
url: "https://arxiv.org/abs/2612.15486"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "性能向上や細部形状の復元は論文著者らの実験報告に基づく。独立した再現確認は行っていない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2131041265357660210"]
fetched_at: "2026-12-28T01:03:02.942988+00:00"
---

# CROSSBOW: Efficient Cross-gated 4D Representation Refinement Built On Frozen Weights for High-Resolution Reconstruction

## テーマ

- CROSSBOWは、動画ベースの3D/4D再構成で細い構造や物体境界の形状が失われる課題に対し、凍結済み再構成モデルの中間特徴を高解像度化する軽量アダプターを提案する論文。

## 著者の主張

- 著者らは、凍結した2D基盤モデルから高解像度特徴を取り出し、フレームごとのゲート付きcross-attentionを通じて凍結済み動画エンコーダーの中間ブロックへ注入する方法を説明している。D4RTへの適用では、学習対象をCROSSBOWアダプターに限定し、CROSSBOW-Sで20.8M、CROSSBOW-Lで57.6Mのパラメーターを学習したと報告。論文の比較実験では、動画深度および点群推定の誤差改善を報告し、VGGTおよびVGGT-Ωへの適用も評価している。これらは論文著者らの実験結果である。

## 裏取り・注意点

- arXiv掲載の著者論文に手法と実験の説明がある。CROSSBOWの説明や効果は著者らの記述・評価として扱う。論文記載の実験条件以外での再現性や実用上の効果は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載論文（著者：Jisang Han、Pedro Vélez、Mehdi S. M. Sajjadi、Seungryong Kim、Thiemo Alldieck）。

## 変更履歴

- 2026-12-28: 初回登録
