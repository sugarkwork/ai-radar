---
name: "LingSante-3.1-air-VL-MXFP4"
genre: "other"
url: "https://huggingface.co/inclusionAI/LingSante-3.1-air-VL-MXFP4"
model: "inclusionAI/LingSante-3.1-air-VL-MXFP4"
license: "mit"
downloads: 1016
likes: 11
created: "2026-11-18"
updated: "2026-11-23"
flags: []
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2125545033734479885"]
fetched_at: "2026-12-28T21:22:55Z"
---

# LingSante-3.1-air-VL-MXFP4

## 出来ること

- 配布者は、テキストと画像を入力でき、医療画像レポート、皮膚・食事・検査レポートを含むマルチモーダルな健康評価、医療情報検索・根拠統合、医療GUIエージェントを主な用途として説明している。検索・ツール利用・GUI操作には、状態管理や操作検証を行う外部環境が必要。医療用途では出力に誤りや欠落があり得て、専門家の助言・診断・治療の代替にはならないと配布者が注意している。

## 目的・背景

- 医療分野の研究・評価向け視覚言語モデル。これは元モデル LingSante-3.1-air-VL から作られたMXFP4量子化版。配布ページに示されたベンチマーク値は元モデルの結果であり、この量子化チェックポイントの測定値ではない。臨床的有効性を示す独立検証結果として扱わない。

## 収録ファイル

- Safetensors形式の重みを含むモデル配布物。配布ページ記載の全ファイル合計は64.80 GiB（69.58 GB）。専門家重みはMXFP4、選択された言語モデル行列はFP8、残りはBF16またはFP32を保持する混合精度チェックポイント。

## 実行条件

- 配布者の推奨例は4基の141GB級GPU、SGLang TP4。8基の80GB NVIDIA H100/H800ではTP8の例も記載。モデルカードは対応する独自SGLangビルド、FlashInfer MXFP4 MoEバックエンド等を要求しており、メモリ・速度はハードウェア、カーネル、並列化、バッチサイズ、系列長などに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのQuickstartにあるSGLang例では、指定コンテナを取得し、MODEL_PATHをこのリポジトリに設定して、CUDA GPUを使い `python3 -m sglang.launch_server` を起動する。TPサイズ、コンテキスト長、FlashInferのMoEバックエンド、ling3のtool-call/reasoning parser等を設定する。利用例はモデルカード記載の手順であり、ここでは実機実行を確認していない。

## 変更履歴

- 2026-12-28: 初回登録
