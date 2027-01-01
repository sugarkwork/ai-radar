---
name: "LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies"
genre: "3d-motion"
url: "https://arxiv.org/abs/2611.34940"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "研究論文の主張を記載したもので、独立した実機検証や再現性確認は行っていない。公開ページには配布コードの案内がなく、利用可能な実装・実行条件は確認できない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2126194309800050940"]
fetched_at: "2027-01-01T02:22:54.356062+00:00"
---

# LuxAvatar: Real-Time Relightable Head Avatars via Causal Neural Shading of 3D Intrinsic Proxies

## テーマ

- 単一のポートレートから、動きと照明を制御できる頭部アバターを生成する研究。

## 著者の主張

- 著者らは、アニメーション可能な3D intrinsic Gaussian proxyで形状と反射特性を分け、変形後のPBRバッファを生成し、それを条件とする因果的なニューラルシェーダーで目標照明下の映像を合成する手法を提示している。論文要旨では、複数ステップの双方向 relighting teacher から2ステップの因果シェーダーへ蒸留し、リアルタイムのストリーミングを実現すると説明している。

## 裏取り・注意点

- 上記の方式と性能上の説明は論文著者の主張。arXiv掲載ページで研究論文と公開日を確認したが、独立した動作確認はしていない。ページ上で配布コードや利用条件は確認できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2611.34940

## 変更履歴

- 2027-01-01: 初回登録
