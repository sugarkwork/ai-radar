---
name: "生成AI研究室(205) ComfyUI-Mie-Tela 0.18.1→0.19.1の変更点"
genre: "article"
url: "https://make-profit.net/2026/12/15/genai-lab-205-comfyui-mie-tela-0-18-1-to-0-19-1-dec-14-four-releases-dynamic-multi-lora-rows-strength-minus-10-to-10-audio-latents-on-40hz-tick-124-frames-207-audio-steps-examples-0-5mp-5s-pika-4-plus/"
published: "2026-12-15"
flags: []
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/Phantom_202601/status/2132586104079724609"]
fetched_at: "2026-12-26T13:00:17.303089+00:00"
---

# 生成AI研究室(205) ComfyUI-Mie-Tela 0.18.1→0.19.1の変更点

## テーマ

- ComfyUI-Mie-Telaの2026年12月14日リリース4件（0.18.1〜0.19.1）について、LoRA設定、音声潜在、再生時のcodec preload、常駐可否表示の変更点をまとめた記事。

## 著者の主張

- 著者は、Tela Add LoRAでファイルを選ぶと設定行が増え、行ごとに適用モード（auto / fold / branch / ref）と強度（−10〜10、既定1）を設定できると説明する。また、音声潜在を40Hz刻みに合わせ、124フレームの例で207音声stepを再利用できること、replay時にcodec preloadを自動で無効化すること、Tela Check Runtimeがモデル常駐の可否を示すことを紹介。例の設定として0.5MP・5秒・Pika 4+2を挙げている。著者は当該版を未実測と明記している。

## 裏取り・注意点

- 記事は変更点をREADME差分から拾ったと記し、一次配布元としてMieMieeeee/ComfyUI-Mie-Telaを案内している。GitHub READMEはComfyUI上でTela runtimeを使うプラグインであることを説明し、同機能群の説明とリリース履歴を掲載している。記事の具体的な版別数値・挙動は記事内の説明として扱い、独立実測済みの結果とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と公開日の表示：[対象記事](https://make-profit.net/2026/12/15/genai-lab-205-comfyui-mie-tela-0-18-1-to-0-19-1-dec-14-four-releases-dynamic-multi-lora-rows-strength-minus-10-to-10-audio-latents-on-40hz-tick-124-frames-207-audio-steps-examples-0-5mp-5s-pika-4-plus/)
一次配布元：[ComfyUI-Mie-Tela公式GitHub README](https://github.com/MieMieeeee/ComfyUI-Mie-Tela)

## 変更履歴

- 2026-12-26: 初回登録
