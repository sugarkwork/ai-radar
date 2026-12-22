---
name: "PhysDiff: Physics-Guided Human Motion Diffusion Model"
genre: "article"
url: "https://nvlabs.github.io/PhysDiff/"
published: "2023-08-18"
flags: ["unverified"]
risk_notes: "手法と「全データセットで物理的妥当性が78%超改善」という結果は著者らの報告。独立した再現・実用上の有効性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135193608613511402"]
fetched_at: "2026-12-22T17:56:13.451090+00:00"
---

# PhysDiff: Physics-Guided Human Motion Diffusion Model

## テーマ

- 人間の動作を生成する拡散モデルに物理シミュレーションを組み込み、足滑り、浮き、地面への貫通などの物理的に不自然な動作を抑える研究。ICCV 2023 Oral。

## 著者の主張

- 著者らは、拡散ステップで予測した動作を物理シミュレータ上の動作模倣で投影し、その結果を次の拡散ステップに戻す手法を提案している。論文要旨では、単純な後処理では得られない反復的な物理制約の導入と、評価した全データセットで物理的妥当性が78%超改善したことを報告している。これらは著者らの説明・実験結果であり、独立検証済みの結果としては扱わない。

## 裏取り・注意点

- 公式プロジェクトページとarXivの論文情報を確認。実験値は著者らの報告で、独立した再現や実用上の有効性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページ: https://nvlabs.github.io/PhysDiff/\n論文・公開履歴: https://arxiv.org/abs/2212.02500

## 変更履歴

- 2026-12-22: 初回登録
