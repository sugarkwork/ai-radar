---
name: "Back to Pixels: Lifting Latent Video Diffusion into Pixel Space"
genre: "article"
url: "https://arxiv.org/abs/2611.17336"
published: "2026-11-12"
flags: ["unverified"]
risk_notes: "性能・品質・操作応答に関する記述は論文著者およびプロジェクトページの報告であり、独立した実測ではない。実用性や再現性は未確認（unverified）。"
type: "article"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/Machinedelusion/status/2121809665453351410"]
fetched_at: "2026-12-17T08:26:54.199340+00:00"
---

# Back to Pixels: Lifting Latent Video Diffusion into Pixel Space

## テーマ

- 潜在空間で動画を生成する事前学習済みモデルを、各フレームを画素空間で直接生成する方式へ移行するPixVidを紹介する研究論文。

## 著者の主張

- 著者らは、事前学習済み潜在動画モデルの拡散トランスフォーマーを維持し、VAEを畳み込み式のdetailer headに置き換えて画素を出力すると説明している。手順として、オフラインの線形pixel–latent alignmentを事前学習済みpatch embeddingに融合して初期化し、timestep calibrationで信号対雑音比を合わせ、潜在モデルからDiTを初期化する。さらに、clean video予測と大きなnoise shiftが品質に重要だと述べる。解像度を2倍にする構成では、2×2平均ダウンサンプリングをpatch embeddingに融合し、nearest-neighbor upsamplingで初期化した新しいdetailer headのup blockを追加する。論文とプロジェクトページは、Wan2.1-14Bからfine-tuneし、同じフレーム当たりトークン数で2倍の解像度を生成し、各アクションを次のフレームに反映すると報告している。これらは著者らの説明・結果である。

## 裏取り・注意点

- arXiv掲載の論文概要と著者のプロジェクトページで方式の説明を確認した。プロジェクトページには、patch size 16で832×480の30×52トークン、patch size 32の1664×960で同じ30×52トークンを使う例が掲載されている。また、時間方向に因果的なdetailer headが直前2フレームの特徴をキャッシュし、DiTトークン到着後に各フレームを復号する構成と説明されている。技術的な手順の出典は論文およびプロジェクトページ自体。性能・品質の独立検証、実用性、再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文（arXiv、2026-11-12提出）: https://arxiv.org/abs/2611.17336
著者のプロジェクトページ: https://chenshuo20.github.io/PixVid/

## 変更履歴

- 2026-12-17: 初回登録
