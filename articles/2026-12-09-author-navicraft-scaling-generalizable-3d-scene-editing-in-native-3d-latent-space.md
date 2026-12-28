---
name: "NaviCraft: Scaling Generalizable 3D Scene Editing in Native 3D Latent Space"
genre: "article"
url: "https://arxiv.org/abs/2612.14469"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "実用時の再現性や動作は未確認。論文の性能・一貫性に関する記述は著者らの報告であり、独立実測ではない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2131011060782027019"]
fetched_at: "2026-12-28T01:44:33.543730+00:00"
---

# NaviCraft: Scaling Generalizable 3D Scene Editing in Native 3D Latent Space

## テーマ

- NaviCraftによる、画像から得た共有3D潜在表現をテキスト指示で編集する手法。論文は、複数視点にまたがる編集の一貫性を狙った研究として説明している。

## 著者の主張

- 著者らは、NaviVAEが姿勢情報のない1枚以上の画像をコンパクトなネイティブ3D潜在表現へ統合し、NaviCraftがその表現をテキスト指示で編集すると述べている。論文では、事前学習済み拡散トランスフォーマーを専用マッピング機構とflow matchingで適応し、4段階の学習に強化学習を含める構成を説明。NaviEdit-1M（100万件の編集サンプル）と、200シーンからなるNaviEdit-Benchも報告している。性能やクロスビュー一貫性に関する評価は著者らの報告。

## 裏取り・注意点

- arXivの書誌情報で著者、題名、2026-12-09の投稿日を確認。要旨には、未姿勢付けの視点を統合するNaviVAE、ネイティブ3D潜在空間でのテキスト誘導編集、4段階の学習戦略が記載されている。実用時の再現性や動作は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文ページ](https://arxiv.org/abs/2612.14469)

## 変更履歴

- 2026-12-28: 初回登録
