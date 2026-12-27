---
name: "ERNIE 5.5 Flash Preview"
genre: "model-serving"
url: "https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview"
model: "baidu/ERNIE-5.5-Flash-Preview"
license: "apache-2.0"
downloads: 29022
likes: 412
created: "2026-11-23"
updated: "2026-12-07"
flags: ["unverified"]
risk_notes: "Preview版は後学習中の中間チェックポイントで、能力は今後変わる可能性がある。制作例や性能評価はBaiduによる報告で、独立検証や再現性は未確認。Apache 2.0の適用対象はPreviewのウェイトで、基盤のERNIE 5.5 Flash Baseには別ライセンスが適用される。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/NFT_Chen/status/2125079817754464635"]
fetched_at: "2026-12-27T21:41:43+00:00"
---

# ERNIE 5.5 Flash Preview

## 出来ること

- テキスト入出力のMoE言語モデル。Baiduはコーディング、知識作業、コンテンツ制作のほか、テキスト指示からスクリプトを作成してBlenderやCADを操作する3Dモデリングを用途として説明している。公式記事ではBlender Python APIによる空港・旅客機などの制作例を紹介している。効果や制作例はBaiduの説明・報告であり、独立検証済みの結果ではない。

## 目的・背景

- ERNIE 5.5 Flash Baseを基に後学習したPreviewモデル。公式モデルカードによれば、総パラメータ数280B、トークンあたりの活性化パラメータ数14B、コンテキスト長1,048,576トークン。後学習途中のチェックポイントで、一部能力は今後の学習で変わる可能性がある。

## 収録ファイル

- 公式Hugging Faceリポジトリでモデルウェイトを配布。モデルカードはPreviewのウェイトにApache License 2.0を適用すると明記している。ERNIE 5.5 Flash Baseは別ライセンス。

## 実行条件

- 公式モデルカードはSGLangまたはvLLMでのサービングと、NVIDIA Megatron-Bridgeによる微調整を案内している。既定の配布物はFP4 expert weightsを含み、FP4カーネル非対応のハードウェア向けにFP8またはBF16版も案内。公式vLLM-ERNIE READMEはNVIDIA GPUのみ対応と記載している。

対応言語: モデルカードの言語メタデータは英語・中国語。利用可能な自然言語の完全な範囲は明記されていない。（出典: https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview/blob/main/README.md）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカード掲載のSGLang例では `python3 -m sglang.launch_server --model-path baidu/ERNIE-5.5-Flash-Preview --host 0.0.0.0 --port 30000` でサーバーを起動し、OpenAI互換の `/v1/completions` にリクエストする。長い入力ではSGLangの `--context-length` またはvLLMの `--max-model-len` を増やす。微調整はBF16リポジトリから始めることを推奨している。

## 変更履歴

- 2026-12-27: 初回登録
