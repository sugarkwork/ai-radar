---
name: "ShaderArt: Image-Conditioned Shader Code Generation with Vision-Language Models"
genre: "article"
url: "https://arxiv.org/html/2612.47350v1"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "結果は論文著者によるShadeSet上の評価報告で、独立実測ではない。評価対象は合成された2Dの図形・グラデーションであり、複雑な照明、3D形状、ノイズテクスチャへの適用や実制作での再現性は示されていない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2138905067939922110"]
fetched_at: "2027-01-02T08:37:54.320022+00:00"
---

# ShaderArt: Image-Conditioned Shader Code Generation with Vision-Language Models

## テーマ

- 画像を参照してGLSLシェーダーコードを生成するShaderArtと、学習・評価用データセットShadeSetを扱う研究論文。静止画像および短いアニメーションから、対応するシェーダーの生成を目指す。

## 著者の主張

- 著者らはQwen2.5-VL-7BをLoRAでファインチューニングし、生成コードのレンダリング結果と参照画像をCLIPで比較する報酬を使ったGRPOで追加学習したと説明している。ShadeSetは静的・動的データ各90,000件、合計180,000件で、動的データは各アニメーションを8フレームで表す。著者らのShadeSetテスト評価では、GPT-5.5との比較でCLIP距離を61.1%、ピクセル単位L1距離を30.7%低減したと報告している。

## 裏取り・注意点

- 論文本文とarXivの提出情報で、方式、データセット規模、評価値、著者および公開日を確認。これらの性能値は論文著者による評価報告。対象は合成された単純な2D構図であり、論文は複雑な照明、3D形状、ノイズベースのテクスチャを対象外としている。実制作やより幅広い手描きシェーダーへの転移は論文内で実証されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文HTML: https://arxiv.org/html/2612.47350v1
arXiv書誌・提出日: https://arxiv.org/abs/2612.47350

## 変更履歴

- 2027-01-02: 初回登録
