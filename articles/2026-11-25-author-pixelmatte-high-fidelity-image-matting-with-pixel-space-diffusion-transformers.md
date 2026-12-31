---
name: "PixelMatte: High-Fidelity Image Matting with Pixel-Space Diffusion Transformers"
genre: "article"
url: "https://white-yc.github.io/pixelmatte/"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "評価値と推論時間は論文著者による報告で、独立した再現・実測は確認していない。実用条件や再現性も未確認。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2126043060924785111"]
fetched_at: "2026-12-31T14:01:55.230035+00:00"
---

# PixelMatte: High-Fidelity Image Matting with Pixel-Space Diffusion Transformers

## テーマ

- PixelMatteによる、ピクセル空間の拡散Transformerを用いた画像マッティング。

## 著者の主張

- 著者らは、RGB画像・trimap・ノイズ付きalpha matteを空間的に揃えたpixel tokenとして扱い、VAEや追加の条件エンコーダなしで1回のforward passからalpha matteを予測すると説明している。LayerShiftは領域単位の不透明度を、High-Pass Refinerは境界の細部を補正する設計。論文の表では、RenderMatteとの比較でP3M-500-NPのSADが6.2から4.3、AM-2Kが6.5から4.4に改善したと報告されている。

## 裏取り・注意点

- 公式プロジェクトページと論文要旨で、手法、構成要素、評価値を確認。比較値や効果は著者の実験報告であり、独立実測ではない。実用環境での動作・再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページ: https://white-yc.github.io/pixelmatte/ 。論文公開日: 2026-11-25、arXiv: https://arxiv.org/abs/2611.34929

## 変更履歴

- 2026-12-31: 初回登録
