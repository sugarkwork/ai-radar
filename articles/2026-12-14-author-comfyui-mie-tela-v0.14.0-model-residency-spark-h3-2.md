---
name: "ComfyUI-Mie-Tela v0.14.0のModel ResidencyとSpark-H3 2段処理の設定・作者実測"
genre: "article"
url: "https://make-profit.net/2026/12/12/genai-lab-182-comfyui-mie-tela-v0-14-0-model-residency-keep-tela-worker-between-jobs-and-two-stage-passes-native-replay-tela-v0-5-19-spark-h3-attention-rtx-5080-two-stage-118-0s-to-102-3s-minus-13-pct/"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "作者は記事をREADMEと差分に基づく整理で、当方未検証と明記。118.0秒から102.3秒への比較は作者報告であり独立実測ではない。記事記載の精製段条件はTela v0.5.1となっている一方、機能要件はv0.5.19と記載されており、測定に使った正確なTelaバージョンは記事内で整合しない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2131545783241752906"]
fetched_at: "2026-12-27T14:04:38.597303+00:00"
---

# ComfyUI-Mie-Tela v0.14.0のModel ResidencyとSpark-H3 2段処理の設定・作者実測

## テーマ

- ComfyUI-Mie-Tela v0.14.0のModel Residencyとnative replay、およびSpark-H3 attentionを使った2段動画処理の設定・比較。記事はTelaワーカーと重みをジョブ間や生成段から精製段の間で保持する仕組みを説明している。

## 著者の主張

- 記事によると、Model Residencyはモデル構成が同じでVRAMに余裕がある場合にワーカーと重みを保持し、ComfyUIがVRAMを必要とするとTela側が解放する。設定はAutomatic、Release After Run、Follow Server Default。native replayは精製段でTela CLIを都度起動せず、常駐PythonワーカーからH3ライブラリを呼び出す方式で、記事はTela v0.5.19かつバージョンとABIが一致する場合に有効と説明する。Spark-H3の作者比較は、Windows・RTX 5080・VRAM予算8GB、Ref2VAで107フレームを生成し864×480から1152×640へ拡大、Pika Ref2VA (pika_6)とTaoMate (Euler、3 step、denoise 0.2)、seed 2組の平均で、denseが全体118.0秒、sparkが102.3秒。記事本文では測定環境のTelaバージョンがv0.5.1と記されている。

## 裏取り・注意点

- 対象記事はREADMEと差分に基づく整理で、記事執筆者自身が未検証と記載。公式プラグインREADMEのModel residency節も、対応するランタイムと互換ComfyUIメモリ管理、VRAM条件を説明している。作者比較の短縮時間は記事内の報告として扱い、独立測定済みとは扱わない。記事の機能要件v0.5.19と測定条件欄のv0.5.1は食い違っており、測定時の正確なランタイム版は確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://make-profit.net/2026/12/12/genai-lab-182-comfyui-mie-tela-v0-14-0-model-residency-keep-tela-worker-between-jobs-and-two-stage-passes-native-replay-tela-v0-5-19-spark-h3-attention-rtx-5080-two-stage-118-0s-to-102-3s-minus-13-pct/
公式プラグインREADME: https://github.com/MieMieeeee/ComfyUI-Mie-Tela/blob/main/README.md
Tela v0.5.19公式リリース: https://github.com/sfumato-ai/tela/releases/tag/v0.5.19

## 変更履歴

- 2026-12-27: 初回登録
