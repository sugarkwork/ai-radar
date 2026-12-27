---
name: "ComfyUI-Mie-Tela v0.14.0のModel Residency・native replayとSpark-H3比較"
genre: "article"
url: "https://x.com/Phantom_202601/status/2131545981233832116"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "記事は2026-12-11時点のREADMEと差分を参照したスナップショット。現在の公式READMEは後続版の内容を含むため、記事記載の版固有条件を現行仕様として扱わないこと。Spark-H3比較は記事記載の作者実測であり、独立検証は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2131545981233832116"]
fetched_at: "2026-12-27T14:02:24.633921+00:00"
---

# ComfyUI-Mie-Tela v0.14.0のModel Residency・native replayとSpark-H3比較

## テーマ

- ComfyUI-Mie-Tela v0.13.0からv0.14.0への変更、TelaランタイムのModel Residencyとnative replay、Spark-H3 attentionの比較を解説する技術記事。

## 著者の主張

- 記事によると、v0.14.0ではTelaのワーカーと読み込み済み重みをジョブ間や二段処理の間で保持するModel Residency、および精製段を常駐PythonワーカーからH3ライブラリで実行するnative replayが追加された。記事は、Spark-H3 attentionをRTX 5080、Tela VRAM予算8GBの二段処理で比較し、ワークフロー全体がdense設定の118.0秒からspark設定の102.3秒になったと、README掲載の作者実測として紹介している。

## 裏取り・注意点

- 記事本文は2026-12-11時点のREADMEと差分を参照したと明記し、著者自身も未検証としている。Spark-H3の数値は記事が紹介する作者実測で、独立実測の結果ではない。現行READMEには後続版の変更が含まれるため、記事の版固有情報と現行仕様は区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（公開日、版間の変更、Model Residencyとnative replayの条件、Spark-H3比較の条件・数値）: https://make-profit.net/2026/12/12/genai-lab-182-comfyui-mie-tela-v0-14-0-model-residency-keep-tela-worker-between-jobs-and-two-stage-passes-native-replay-tela-v0-5-19-spark-h3-attention-rtx-5080-two-stage-118-0s-to-102-3s-minus-13-pct/

現行公式README（後続版の仕様確認。記事当時の状態を示す資料ではない）: https://github.com/MieMieeeee/ComfyUI-Mie-Tela/blob/main/README.md

## 変更履歴

- 2026-12-27: 初回登録
