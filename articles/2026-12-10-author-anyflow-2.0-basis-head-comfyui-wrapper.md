---
name: "AnyFlow 2.0 の basis head が実行時に適用されない問題と ComfyUI wrapper の修正・再計測"
genre: "video-gen"
url: "https://make-profit.net/2026/12/10/genai-lab-177-anyflow-2-0-basis-head-was-not-applied-at-runtime-confirmed-one-line-fix-args-3-transformer-options-re-measured-rtx-5060-ti-16gb-fixed-1gpu-448-464s-2gpu-334s-fixed-run1-run2-pixel-pcm-i/"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "RTX 5060 Ti環境の計測値や画質評価は記事著者の報告であり、独立実測ではない。記事自身も2枚生成の334.4秒はGPU0側でLoRAが外れていた値と後日訂正しており、速度比較には使えない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2131543953401155626"]
fetched_at: "2026-12-27T14:40:01.634901+00:00"
---

# AnyFlow 2.0 の basis head が実行時に適用されない問題と ComfyUI wrapper の修正・再計測

## テーマ

- AnyFlow 2.0のComfyUI公式ノードでbasis headが実行時に適用されない問題を調べ、wrapperの引数処理を修正して出力を再比較した記事。

## 著者の主張

- 著者は、ComfyUIがtransformer_optionsを4番目の位置引数として渡す一方、AnyFlow 2.0のwrapperがkwargsだけを参照していたためheadがNoneとなり、通常の出力層にフォールバックしていたと報告。kwargsに値がない場合にargs[3]を参照する修正を別環境で行い、修正版ではheadが有効になったログを確認したという。同じ設定で修正版を2回実行し、RGBフレームと音声PCMは一致、未修正版とは不一致だったと記載している。

## 裏取り・注意点

- 記事には、分離したComfyUI環境での対照ログ、修正箇所、設定、実行手順が記載されている。著者のRTX 5060 Tiでの時間・出力比較は著者による報告。公式NVlabs/AnyFlowのPR #21は、transformer_optionsを位置引数から取得する変更を説明し、2026-12-10にanyflow2-comfyuiブランチへマージされたことを確認できる。記事は後日、2枚生成334.4秒の測定ではGPU0側でLoRAが外れていたと追記しており、その値を速度比較に使えないとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://make-profit.net/2026/12/10/genai-lab-177-anyflow-2-0-basis-head-was-not-applied-at-runtime-confirmed-one-line-fix-args-3-transformer-options-re-measured-rtx-5060-ti-16gb-fixed-1gpu-448-464s-2gpu-334s-fixed-run1-run2-pixel-pcm-i/
公式NVlabs/AnyFlow PR #21: https://github.com/NVlabs/AnyFlow/pull/21

## 変更履歴

- 2026-12-27: 初回登録
