---
name: "H3 Temporal Upscaler V3 Sharpens Fast Motion in Latent Space"
genre: "article"
url: "https://comfyui-wiki.com/en/news/2026-12-22-h3-temporal-upscaler-v3"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "unverified：画質改善と実行時間は作者の報告に基づく。5秒・480pの約34〜40秒はPass 2のみの値で、全工程の時間ではない。この値の測定機材・設定の全条件は該当記述から確定できない。独立した実用・再現性検証は未確認。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/sep_is_heim/status/2136224901140709518"]
fetched_at: "2026-12-25T05:16:18.902982+00:00"
---

# H3 Temporal Upscaler V3 Sharpens Fast Motion in Latent Space

## テーマ

- MiniMax H3 Temporal Upscaler 4x V3を使い、動画の高速動作で発生する滲みや残像を潜在空間で修復する方法。ComfyUIへのノード・重みの配置と、用途別ワークフローを紹介する。

## 著者の主張

- 記事は、動きの位置ずれを画素単位で予測して融合前に補正する方式、fp32正規化と窓付き3D attention、16:9・9:16・1:1の学習素材を紹介している。関連READMEでは、動きの激しい区間を選別し、Pass 2で1〜2ステップの修復を行うと説明する。作者は1ステップ設定で5秒・480pのPass 2に約34〜40秒と報告している。

## 裏取り・注意点

- 記事とプロジェクトREADMEに手順・設定名の一致を確認。最小例の01_Temporal_Upscaler_Example.jsonはComfyUI Core 0.48以降を使用する。ノードをComfyUI/custom_nodes/へ配置し、V3のsafetensorsをComfyUI/models/h3_temporal_models/へ置いて再起動する。1ステップ修復はPass-2 Scheduleをdistilled_1step_desmearに変更する。高解像度化のPass 3には別の空間アップスケーラーが必要。READMEの比較結果は作者による報告で、記事による独立評価とは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事：https://comfyui-wiki.com/en/news/2026-12-22-h3-temporal-upscaler-v3
関連README：https://github.com/HyRo34/Minimax-H3-Temporal-Latent-Upscaler
重みの配布先：https://huggingface.co/BobMcoy/MinimaxH3_Temporal_Upscaler4x

## 変更履歴

- 2026-12-25: 初回登録
