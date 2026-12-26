---
name: "Qwen4-35B-A3B Tegiwa-JA uncensored LoRA"
genre: "other"
url: "https://huggingface.co/rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored-LoRA"
model: "rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored-LoRA"
license: "apache-2.0"
downloads: 85
likes: 0
created: "2026-12-12"
updated: "2026-12-16"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2132449880866247026"]
fetched_at: "2026-12-26T17:09:47Z"
---

# Qwen4-35B-A3B Tegiwa-JA uncensored LoRA

## 出来ること

- Qwen4-35B-A3B系モデル向けのLoRAアダプター。配布者は、日本語応答への外国語混入や思考トークン数の低減、元モデルが拒否する依頼への応答を特徴として説明している。評価値は配布者の報告であり、独立検証ではない。

## 目的・背景

- 配布者の説明では、L4-35（元モデルの層4〜35から拒否方向を除去したモデル）にLoRA追加学習したもの。配布物は学習済みアダプターのみ。

## 収録ファイル

- `adapter_model.safetensors`（32.5 MB、LoRA重み）と`adapter_config.json`（3.4 KB、PEFT 0.22.0形式）。設定はrank 16、alpha 32、dropout 0。

## 実行条件

- L4-35の重みにマージして使用する。配布者によるとL4-35はGGUFのみで、PEFTで扱うにはL4-35の編集を反映した重みをベースモデルとして用意する必要がある。公式Qwen4-35B-A3Bにそのまま適用しても、配布ページの評価対象と同じモデルにはならない。

対応言語: モデルカードのメタデータは日本語（ja）と英語（en）を掲げている。これはメタデータ上の記載で、対応範囲の詳細はREADMEに記載なし。（出典: https://huggingface.co/rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored-LoRA/blob/main/README_ja.md）
日本語対応: 日本語対応を掲げ、日本語応答への外国語混入率を評価したと配布者が報告。日本語97問の評価であり、実利用全般の品質を保証するものではない。（出典: https://huggingface.co/rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored-LoRA/blob/main/README_ja.md）

## 使い方

- 配布者は、アダプターをL4-35の重みにマージし、スケールをalpha / rank = 2とするよう案内している。すぐ使う場合は、配布者が案内するマージ済みBF16版またはGGUF版を利用する。

## 変更履歴

- 2026-12-26: 初回登録
