---
name: "YuE2 (Comfy-Org)"
genre: "tts-audio"
url: "https://huggingface.co/Comfy-Org/YuE2"
flags: ["unverified"]
risk_notes: "元投稿は fp8 重みに言及するが、配布元で確認できた表記は BF16 と INT8 ConvRot。fp8 配布は確認できない。"
model: "Comfy-Org/YuE2"
downloads: 237743
likes: 355
created: "2026-09-11"
updated: "2026-12-22"
license: "cc-by-nc-4.0"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/wquguru/status/2122910452586041812"]
fetched_at: "2026-12-23T13:12:00Z"
---

# YuE2 (Comfy-Org)

## 出来ること

- 配布元は音楽カバーとテキストからの音楽生成用ワークフローを掲載している。ACE Music V1 Flash と組み合わせた例もある。

## 目的・背景

- m-a-p/YuE2-3B と m-a-p/SheetSage2 を ComfyUI 向けに再パッケージした配布物。

## 収録ファイル

- 主な重みは checkpoints/yue2_3b_bf16.safetensors、checkpoints/yue2_3b_int8_convrot.safetensors、audio_encoders/sheetsage2_bf16.safetensors。

## 実行条件

- ComfyUI 向け。配布ライセンスは CC BY-NC 4.0。必要 VRAM、対応 OS、最低 ComfyUI バージョンはモデルカードでは明示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの配置図に従い、BF16 チェックポイントを ComfyUI/models/checkpoints/ に、SheetSage2 を ComfyUI/models/audio_encoders/ に配置する。モデルカードの Workflows から用途に合う例を参照する。

## 変更履歴

- 2026-12-23: 初回登録
