---
name: "Anima-Gem-2.9B"
genre: "image-gen"
url: "https://huggingface.co/zamay/Anima-Gem-2.9B"
model: "zamay/Anima-Gem-2.9B"
license: "other"
flags: ["unverified"]
risk_notes: "投稿が比較するv3の仕様・改善点は取得できたモデルカードでは確認できない。カードの推奨版はv2。複数人物、ポーズ、指示追従などのv3の改善は投稿者の記述であり、独立した検証結果は未確認。"
downloads: 15545
likes: 16
created: "2026-12-17"
updated: "2026-12-20"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/sep_is_heim/status/2134849337226084668"]
fetched_at: "2026-12-21T11:43:45Z"
---

# Anima-Gem-2.9B

## 出来ること

- Anima系の拡散モデルを利用したアニメ調の画像生成。配布元はキャラクタータグと自然文を組み合わせた入力を推奨している。

## 目的・背景

- 配布元によると、40層のAnima-2.9Bを基に日本のPixiv系2Dイラスト向けに追加学習したモデル系列。v2の比較評価は配布元によるもので、投稿中のv3の評価とは区別する。

## 収録ファイル

- モデルカードには約5.84GBのv2、v1.1、v1のsafetensors、v1.1のDiffusers用フォルダ、作例と評価資料、LICENSE.mdが記載されている。v3の収録は確認できていない。

## 実行条件

- 配布元の手順ではComfyUI 0.33.1以降、またはForge Neoを使用。Text Encoderにqwen_3_06b_base.safetensors、VAEにqwen_image_vae.safetensorsが必要。モデル重みには非商用制限がある。生成画像の商用利用はライセンス条件に従う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- v2のsafetensorsをComfyUIのmodels/diffusion_models/またはForge Neoのmodels/Stable-diffusion/に配置し、Text EncoderとVAEを読み込む。推奨設定は28～50 steps、CFG 3.5～5.0、eulerとsgm_uniform。キャラクタータグには作品名タグを添え、場面や照明を自然文で補足する。

## 変更履歴

- 2026-12-22: 初回登録
