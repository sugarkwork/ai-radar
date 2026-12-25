---
name: "PhysSkin++: Real-Time and Generalizable Physics-Based Animation"
genre: "3d-motion"
url: "https://zju3dv.github.io/PhysSkin_plus/"
published: "2026-10-19"
flags: ["unverified"]
risk_notes: "unverified。ページは手法とデモを説明するが、再現可能な実装手順やPhysSkin++本体の配布を確認できない。リンク先の共有GitHub READMEが説明する推論・重みはPhysSkin向けであり、PhysSkin++の実装・動作根拠として扱っていない。実用性・再現性は未確認。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2136461972468310445"]
fetched_at: "2026-12-25T16:17:10.563162+00:00"
---

# PhysSkin++: Real-Time and Generalizable Physics-Based Animation

## テーマ

- 静的な3D形状から連続ニューラルスキニング場を学習し、少数の変形モードによる物理ベースアニメーションにつなげるPhysSkin++の研究プロジェクトページ。

## 著者の主張

- 著者らは、形状に応じた変形部分空間を静的形状から予測し、シミュレーション軌跡による教師データなしで学習すると説明している。ページでは、物理・滑らかさ・直交性の目的を用いた自己教師あり学習、ユーザー制御や接触を伴う低次元シミュレーション、メッシュ・点群・3D Gaussianへの適用、リグアニメーションに弾性変形を加える用途を紹介している。これらはページおよび論文の著者による説明であり、独立した実測結果として確認したものではない。

## 裏取り・注意点

- 公式ページのMethod Overviewでは、静的形状から体積のcubature点と表面点をサンプリングし、形状エンコーダとcross-attentionで連続スキニング場をデコード、物理・滑らかさ・直交性の目的で最適化する流れを説明している。操作可能な境界条件、ドラッグ、平面接触、複数物体接触、リグ補完のデモ項目も掲載されている。一方、ページ上に再現用の実行手順は確認できない。関連GitHub READMEの推論例と配布重みはPhysSkin向けと明記されているため、PhysSkin++の実装や再現性の裏付けには含めない。実用・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページ: https://zju3dv.github.io/PhysSkin_plus/
PhysSkin++ arXiv記録（初回投稿日確認）: https://arxiv.org/abs/2610.26067
共有PhysSkinリポジトリREADME（PhysSkinの配布・推論内容確認）: https://github.com/zju3dv/PhysSkin

## 変更履歴

- 2026-12-25: 初回登録
