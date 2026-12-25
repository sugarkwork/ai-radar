---
name: "Controllable Fluid Motion Synthesis with Video Diffusion Model（SketchFluid）"
genre: "article"
url: "https://arxiv.org/html/2612.24213v1"
published: "2026-12-15"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2133253320966103176"]
fetched_at: "2026-12-25T18:59:06.306316+00:00"
---

# Controllable Fluid Motion Synthesis with Video Diffusion Model（SketchFluid）

## テーマ

- 静止した風景画像内の水などの流体を、動きのスケッチとテキスト条件で制御して動画化するSketchFluidの研究論文。

## 著者の主張

- 著者らは、白から黒へのグラデーションを付けたスケッチから初期の密な動き場を生成し、時間方向の動き予測を行ったうえで、DiTベースの画像から動画への拡散モデルを動き場で制御する構成を説明しています。流体領域マスクで動き場を制限する手順、初期状態からの継続予測と開始・終了状態間の補間にも対応するとしています。論文記載の推論条件は49フレーム、720×480、50 denoising steps、単一NVIDIA H100で動画1本あたり約12分です。これらは論文中の著者報告です。

## 裏取り・注意点

- 論文本文で手法、学習設定、比較条件、制約が確認できます。論文はTora、SG-I2V、MOFA-Videoとの比較を報告し、限界として、岩付近の泡の不安定さや、泥など水以外の素材が水のように動きすぎる例を示しています。論文記載の手順・結果は独立した実機検証ではなく、実用性や再現性は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載の論文本文。公開日: 2026-12-15。

## 変更履歴

- 2026-12-25: 初回登録
