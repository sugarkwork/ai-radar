---
name: "StereoVLM: Binocular Vision-Language Models for Metric 3D Spatial Reasoning"
genre: "article"
url: "https://arxiv.org/abs/2611.27915"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "元投稿にあるStereoVLM-2Bの94.51%、単眼80.82%、無関係な右画像70.16%の比較、およびGPT-6 Astraとの比較の詳細条件は、今回確認したarXiv要約だけでは照合できていない。論文著者の報告値として扱い、独立実測とはみなさない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2125195979141845231"]
fetched_at: "2026-12-28T01:45:43.433562+00:00"
---

# StereoVLM: Binocular Vision-Language Models for Metric 3D Spatial Reasoning

## テーマ

- 較正済みの左右ステレオ画像とカメラ情報を使い、視差や深度、物体の3D位置などを扱う視覚言語モデルStereoVLMと評価ベンチマークStereo3D-Benchの研究。

## 著者の主張

- 論文の著者は、StereoVLMが左右画像の対応付けと視差推定から、較正情報に基づくメートル尺度の深度、意味情報に基づく空間推論までを階層的に学習すると説明している。arXiv要約ではStereoVLM-8BがStereo3D-Benchの深度精度δ₁で95.17%、物体レベル平均スコアで66.98を達成し、幾何学的教師あり学習が5つの空間ベンチマークで平均3.54ポイント、RoboCasaの操作成功率で4.3ポイントの向上をもたらしたと報告されている。これらは論文著者の評価結果であり、独立検証ではない。

## 裏取り・注意点

- arXivの公開要約でStereoVLM、Stereo3D-Bench、較正済み両眼観測、階層的な幾何学学習、および上記の8Bモデルの主要数値を確認した。元投稿の2Bモデルについての94.51%、左画像のみの80.82%、無関係な右画像での70.16%という個別比較は、今回確認した要約には記載がなく詳細条件を照合できていないため、投稿者の紹介値として区別する。実用環境での精度や再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2611.27915

## 変更履歴

- 2026-12-28: 初回登録
