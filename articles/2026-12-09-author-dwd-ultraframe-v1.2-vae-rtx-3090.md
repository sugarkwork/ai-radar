---
name: "DWD UltraFrame v1.2のVAE再エンコードなし延長・ループとRTX 3090ベンチマークを解説する記事"
genre: "video-gen"
url: "https://make-profit.net/2026/12/09/genai-lab-169-dwd-ultraframe-v1-2-zero-vae-encode-native-latent-extend-loop-56s-768x1344-17-frame-block-splice-rtx-3090-78s-29-3db-vs-5b-vae-zero-vae-t2v-photoreal-dense10-relic-studios-dec-2026/"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "RTX 3090の数値はREADMEが第三者測定として掲載する報告値で、ここでは独立再測定していない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2131151699473821714"]
fetched_at: "2026-12-27T23:19:31.801671+00:00"
---

# DWD UltraFrame v1.2のVAE再エンコードなし延長・ループとRTX 3090ベンチマークを解説する記事

## テーマ

- DWD UltraFrame v1.2のComfyUI動画延長・ループ機能と、VAEを介さず前クリップのStage-1 latentを次クリップへ引き継ぐ仕組み。記事はRTX 3090での速度と5B VAEデコードとの比較も紹介する。

## 著者の主張

- 記事によると、`SaveLatent` / `LoadLatent`でlatentを保存・読込し、`DWDUltraFrameExtendSplice`で末尾の17フレーム（5トークン）単位を次クリップの先頭に固定、`JoinExtension`で重複部分を除いて結合する。ループでは先頭トークンを末尾側に固定する。作者のREADMEにも07 ExtendワークフローとStage-1 `denoised_output` の引き継ぎ手順が記載されている。記事およびREADMEは、RTX 3090の1080p・124フレームでwarm 78.0秒、5B VAEとのPSNR約29.3 dB、鮮鋭度約0.53倍、平均輝度差を約+6と報告している。これらは記事・作者READMEに記載された報告値。

## 裏取り・注意点

- Relic-StudiosのREADMEで、17フレーム（5トークン）境界のlatent引き継ぎとExtendデモ、RTX 3090のwarm/cold時間および画質比較表を確認。記事の解説対象は記事そのもの。作者の説明・掲載値と独立した実機検証は区別し、利用環境での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事: https://make-profit.net/2026/12/09/genai-lab-169-dwd-ultraframe-v1-2-zero-vae-encode-native-latent-extend-loop-56s-768x1344-17-frame-block-splice-rtx-3090-78s-29-3db-vs-5b-vae-zero-vae-t2v-photoreal-dense10-relic-studios-dec-2026/
作者の公式ComfyUIリポジトリREADME: https://github.com/Relic-Studios/ComfyUI-DWD-UltraFrame

## 変更履歴

- 2026-12-27: 初回登録
