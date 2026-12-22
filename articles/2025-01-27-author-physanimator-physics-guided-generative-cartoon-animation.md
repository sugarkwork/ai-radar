---
name: "PhysAnimator: Physics-Guided Generative Cartoon Animation"
genre: "video-gen"
url: "https://xpandora.github.io/PhysAnimator/"
published: "2025-01-27"
flags: ["unverified"]
risk_notes: "unverified：公開された説明・論文記載に基づく内容で、こちらでは実用性および再現性を独立に確認していません。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135337055034982540"]
fetched_at: "2026-12-22T16:58:54.445781+00:00"
---

# PhysAnimator: Physics-Guided Generative Cartoon Animation

## テーマ

- 静止したアニメ風イラストの一部を、物理シミュレーションと動画拡散モデルで動かす研究手法 PhysAnimator。

## 著者の主張

- 著者らの説明によると、対象をセグメント化して三角形メッシュを作り、画像空間の変形可能な物体としてシミュレーションする。利用者はエネルギーストロークで外力を指定し、リギング点で動きを拘束・指定できる。シミュレーションから得た光学フローで元画像から抽出したスケッチを変形し、そのスケッチ列と参照イラストをスケッチ誘導動画拡散モデルに入力してフレームを合成する。任意で漫画風フレーム補間モデルを加える。これらは著者らが論文・プロジェクトページで説明する機能と効果であり、独立した実測結果としては扱わない。

## 裏取り・注意点

- 公式プロジェクトページとCVPR 2025論文で処理手順を確認。論文ではTaichiによる変形体シミュレーションやStable Video Diffusion向けのスケッチ誘導ControlNetの学習、補間にToonCrafterを使う設定例も説明されている。実行可能な配布物、一般利用向けの手順、環境要件はこの確認範囲では確認できず、実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [作者の公式プロジェクトページ](https://xpandora.github.io/PhysAnimator/) ／ [CVPR 2025論文（CVF Open Access）](https://openaccess.thecvf.com/content/CVPR2025/papers/Xie_PhysAnimator_Physics-Guided_Generative_Cartoon_Animation_CVPR_2025_paper.pdf) ／ [arXiv掲載ページ](https://arxiv.org/abs/2501.16550)

## 変更履歴

- 2026-12-22: 初回登録
