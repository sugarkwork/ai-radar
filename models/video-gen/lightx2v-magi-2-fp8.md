---
name: "MAGI-2-FP8"
genre: "video-gen"
url: "https://huggingface.co/lightx2v/MAGI-2-FP8"
model: "lightx2v/MAGI-2-FP8"
license: "other"
downloads: 0
likes: 7
created: "2026-12-31"
updated: "2026-12-31"
flags: ["unverified"]
risk_notes: "VRAMの最小要件はモデルカードで確認できず、投稿者が述べる「最小8GB」は未確認。商用利用にはSand AIの別途書面許諾が必要とモデルカードに記載。実用上の再現性は未確認。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2138895345417322712"]
fetched_at: "2027-01-02T01:46:09.112814+00:00"
---

# MAGI-2-FP8

## 出来ること

- MAGI-2の重みをFP8に量子化した動画生成モデル。テキスト、最初のフレーム、またはマルチモーダル参照から、音声同期付き動画を生成するとモデルカードは説明している。配布元記載の全体ダウンロード容量は520.96 GBで、元の構成より49.15%小さい。

## 目的・背景

- LightX2Vによる量子化配布。モデルカードによると、選択したBF16重みを対称per-output-channel方式でFP8 E4M3に変換し、MoE expertごとのFP32スケールを重みとともに保存する。推論時に該当層の活性値をtoken単位で動的量子化する。

## 収録ファイル

- モデルカードによると、MAGI-2 DiT（485.84 GB）、Qwen3.5-27B（31.27 GB）、Wan2.2 VAE・TurboVAED・EAR VAE（3.84 GB）を含む。base/のshard 2〜41、text_encoder/の11 shard、および2つのmodel.safetensors.index.jsonが変更対象と記載されている。

## 実行条件

- モデルカードは利用手順としてLightX2VのMAGI-2推論ガイドを参照するよう案内している。必要VRAM、対応GPU、依存関係の具体的な条件は、このモデルカードから確認できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の取得例: `hf download lightx2v/MAGI-2-FP8 --local-dir /path/to/MAGI-2-FP8`。続いてLightX2VのMAGI-2推論ガイドに従い、取得先を`--model_path`に指定する。FP8はLightX2Vが自動検出すると説明されている。

## 変更履歴

- 2027-01-02: 初回登録
