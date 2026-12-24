---
name: "MPEG-Diffusion: Mixed-Resolution Video Generation"
genre: "video-gen"
url: "https://dennismenn.github.io/mpeg-diffusion/"
published: "2026-11-09"
flags: ["unverified"]
risk_notes: "速度・品質の数値は著者らが掲載した評価結果で、独立検証は未確認。実用環境での再現性も未確認。記事には高速移動する背景で解像度境界が目立つ場合があるとの制約が記載されている。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Machinedelusion/status/2123259216890614158"]
fetched_at: "2026-12-24T17:04:29.574105+00:00"
---

# MPEG-Diffusion: Mixed-Resolution Video Generation

## テーマ

- 動画拡散の計算量を抑える混合解像度生成。重要な領域を高解像度、残りを低解像度で処理し、DiTが生成中に高解像度領域を選ぶ方式を紹介する。記事は画像生成への適用例にも触れている。

## 著者の主張

- 記事は、Wan2.1 14Bで全解像度トークンの30%を処理し、denoisingが4.8倍高速になったと報告する。方法として、DiTの中間特徴から線形層で高解像度領域を選択し、解像度別のK/V cacheと線形写像でattentionを扱い、高・低解像度のlatentを統合してからVAEでデコードすると説明している。これらの性能値と効果は記事および著者らの評価として記載されている。

## 裏取り・注意点

- 記事に記載された手法・設定・評価を技術資料として紹介する。著者らの評価結果は独立実測ではなく、実用環境での再現性は未確認。記事は高速移動する背景で高・低解像度領域の境界が目立つことがあると限界を挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [プロジェクト記事](https://dennismenn.github.io/mpeg-diffusion/)（著者らによる手法、評価、制約の説明）。公開日はarXivの論文ページに「Submitted on 9 Nov 2026」と記載。[arXiv:2611.12069](https://arxiv.org/abs/2611.12069)。

## 変更履歴

- 2026-12-24: 初回登録
