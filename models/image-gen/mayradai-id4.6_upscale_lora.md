---
name: "Ideogram 4.6 Restore LoRA (v1)"
genre: "image-gen"
url: "https://huggingface.co/Mayradai/ID4.6_Upscale_lora"
model: "Mayradai/ID4.6_Upscale_lora"
license: "other"
downloads: 0
likes: 52
created: "2026-12-19"
updated: "2026-12-20"
flags: []
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/SlipperyGem/status/2134564459683446831"]
fetched_at: "2026-12-21T06:58:24Z"
---

# Ideogram 4.6 Restore LoRA (v1)

## 出来ること

- Ideogram 4.6 dev向けの画像編集LoRA。作者によると、小さい画像のぼけ、ノイズ、JPEG圧縮跡を抑え、輪郭や質感を生成し直す。写真とイラストを対象としている。失われた細部は推測生成されるため、証拠保全や本人識別には使用しない。

## 目的・背景

- 低解像度のWeb画像を既存のIdeogram 4.6編集環境で拡大・補修する用途。作者は少数の画像を各1シードで評価し、髪のない表面に線が生じることや、大倍率で質感が硬くなることを報告している。

## 収録ファイル

- モデルカードに `ID4.6_Up_lora.safetensors` と `workflow_ideogram46_restore_4mp.json` が記載されている。配布ファイル一覧の内容は取得できていない。

## 実行条件

- 作者の手順はComfyUI向け。Ideogram 4.6 dev DiT、Qwen3-VLテキストエンコーダー、Ideogram 4.6 VAEを使用。DiTとエンコーダーはint8 ConvRot構成が示されている。非商用ライセンスの条件を確認すること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 1. LoRAを `ComfyUI/models/loras/` に置く。
2. `workflow_ideogram46_restore_4mp.json` を読み込む。
3. 入力画像を指定して実行する。作者の設定はLoRA強度1.0、Euler 12 steps、Ideogram4Schedulerのmu 1.25、std 2.25、alpha 0.25。Magic PromptとSnapbackは無効。出力は約4 MP。
4. モデルカードの指定プロンプトを先頭の `RSTRX.` を含めて使用する。髪状の線や過度な輪郭強調が出る場合、作者は強度0.7〜0.8を案内している。

## 変更履歴

- 2026-12-22: 初回登録
