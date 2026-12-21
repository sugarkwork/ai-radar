---
name: "Minimax-H3-SingularityV3-x-10ErosMax-Ref2VA"
genre: "video-gen"
url: "https://huggingface.co/OliviaRossi/Minimax-H3-SingularityV3-x-10ErosMax-Ref2VA"
model: "OliviaRossi/Minimax-H3-SingularityV3-x-10ErosMax-Ref2VA"
license: "other"
flags: ["unverified"]
risk_notes: "作者の生成品質に関する主張は独立検証されていない。利用前にMiniMax-H3 Community Licenseの条件を確認すること。モデルカードによるとEU、英国、米国、韓国で利用・配布の制限がある。"
downloads: 770
likes: 37
created: "2026-12-19"
updated: "2026-12-20"
type: "model"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/mapte_fireball/status/2134505187020869676"]
fetched_at: "2026-12-21T04:05:02+00:00"
---

# Minimax-H3-SingularityV3-x-10ErosMax-Ref2VA

## 出来ること

- 配布者は、MiniMax-H3 ref2vaの2チェックポイントをPRISM手法でマージし、ComfyUI向けのBF16版とINT8 ConvRot版を提供すると説明している。モデルカードでは、元モデル由来の動き・映像表現・音声映像同期や、人体・ポーズ・動きの特性を組み合わせたとしているが、品質向上は配布者の説明であり独立評価ではない。

## 目的・背景

- 配布者によると、Singularity V3のINT8チェックポイントと10Eros-MaxのBF16チェックポイントをマージし、20.1B rank-8 AdaLN形式に整理したモデル。量子化由来ノイズを抑える目的でRandomized SVDによるスペクトル処理を記載している。

## 収録ファイル

- モデルカード記載のファイルは、BF16版（37.54 GiB）とComfyUI INT8 ConvRot版（19.61 GiB、200 INT8 ConvRot layers）。

## 実行条件

- ComfyUIで使用する場合、標準MiniMax-H3 ref2vaのテキストエンコーダーとaudio/video VAEが必要とモデルカードに記載。GPU要件や必要メモリの目安はカードに明記されていない。ライセンスはMiniMax-H3 Community Licenseで、カードはEU、英国、米国、韓国での利用・配布制限を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- `.safetensors`ファイルを`ComfyUI/models/diffusion_models/`に置き、`UNETLoader` / Load Diffusion Modelで読み込む。標準MiniMax-H3 ref2vaのテキストエンコーダーとaudio/video VAEを組み合わせる。Turbo LoRAはマージ済みではなく、通常のベースステップで使うか、LightX2V等のTurbo LoRAを別途適用できるとモデルカードに記載。

## 変更履歴

- 2026-12-21: 初回登録
