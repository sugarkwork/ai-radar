---
name: "Anima-Gem-2.9B Turbo LoRA"
genre: "image-gen"
url: "https://huggingface.co/aivv73/Anima-Gem-2.9B"
model: "aivv73/Anima-Gem-2.9B"
license: "other"
flags: ["unverified"]
risk_notes: "配布者はTesla T4での速度値を掲載しているが、独立実測ではない。実際の速度や出力は環境・設定で変わる可能性がある。"
downloads: 23742
likes: 24
created: "2026-12-17"
updated: "2026-12-23"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/sep_is_heim/status/2135643589493547435"]
fetched_at: "2026-12-23T15:15:28Z"
---

# Anima-Gem-2.9B Turbo LoRA

## 出来ること

- Anima-Gem-2.9B向けのTurbo LoRA。モデルカードによると、4〜8ステップでの画像生成を想定し、ComfyUI標準の「Load LoRA (Model Only)」で適用できる。配布者はINT8版との組み合わせも記載している。

## 目的・背景

- 配布者は、通常30ステップで行う生成を少ないステップで行う用途として公開している。4〜8ステップ設定と速度向上の数値は配布者による説明・計測結果であり、ここでは独立検証済みの性能として扱わない。

## 収録ファイル

- モデルカード記載の `Anima-Gem-2.9B-Turbo-LoRA.safetensors`（262,292,832 bytes、約262.3 MB）。同じリポジトリにはAnima-Gem-2.9BのBF16版・INT8版も掲載されている。

## 実行条件

- モデルカードの案内はComfyUIまたはForge Neoを対象とし、INT8版についてはComfyUIとcomfy-kitchen、NVIDIA SM 7.5以上を条件としている。共通コンポーネントとしてQwen 0.6BテキストエンコーダーとQwen Image VAEも案内されている。ライセンス表示はCircleStone Labs Non-Commercial License。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Turbo LoRAを `ComfyUI/models/loras/` に配置し、標準の「Load LoRA (Model Only)」で適用する。モデルカードの推奨値はLoRA strength 1.0、6 steps（速度優先は4、細部優先は8）、CFG 1.0、sampler/scheduler `euler` + `simple`（shift 3.0）。配布者はTesla T4上のINT8 + Turbo LoRA、4 stepsで1枚6.48秒と報告している。

## 変更履歴

- 2026-12-23: 初回登録
