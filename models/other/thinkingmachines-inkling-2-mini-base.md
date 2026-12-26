---
name: "Inkling 2 Mini Base"
genre: "other"
url: "https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base"
model: "thinkingmachines/Inkling-2-Mini-Base"
license: "apache-2.0"
downloads: 16587
likes: 700
created: "2026-12-09"
updated: "2026-12-11"
flags: ["unverified"]
risk_notes: "事後学習前の基盤モデルで、提供者はチャットボットや本番環境への直接投入を想定していないと説明している。安全性の事後学習や組み込みの拒否機能はなく、指示追従やチャット動作も標準では備えない。対応言語は「英語、一般的な多言語対応」とされるが、日本語の個別対応・性能水準は不明。独立したベンチマークは公開されていない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/alfredplpl/status/2132394280010514730"]
fetched_at: "2026-12-26T18:39:05+00:00"
---

# Inkling 2 Mini Base

## 出来ること

- テキストと画像を入力し、テキストを出力する事前学習済みマルチモーダル基盤モデル。提供者は研究、ファインチューニング、非アシスタント型のペルソナ作成、中間学習・事後学習手法の実験、解釈可能性研究、基盤モデルの挙動探索などを用途例として挙げている。Tinker上ではLoRAファインチューニングと補完サンプリングを利用できる。

## 目的・背景

- Thinking Machines Labが、事後学習前の基盤モデルの挙動や事後学習技術を研究するためのチェックポイントとして公開。提供者のモデルカードによれば、24層decoder-only Transformerの中間12層を共有重みで3回実行し、各トークンを128専門家中8専門家へルーティングする疎MoE構造。総パラメータ数は26.4B、ループ込みのアクティブパラメータ数は5.4B。

## 収録ファイル

- Hugging Faceで重みを配布。提供者のモデルカードでは、単一チェックポイント約20GB、NVFP4とMXFP8の混合精度と記載。

## 実行条件

- ローカル推論には推論デプロイ用フレームワークと各依存ライブラリが必要。提供者はNVIDIA向けにSGLang、vLLM、Hugging Faceを例示し、DGX Spark 1台をサポート例、その他のGPU環境ではVRAM 32GB以上を推奨している。

対応言語: 英語および一般的な多言語対応と記載。個別言語の列挙や言語ごとの性能水準は確認できない。（出典: https://thinkingmachines.ai/model-card/inkling-2-mini-base/）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページにTransformers、vLLM、SGLangの利用例がある。Transformersではimage-text-to-text pipelineまたはAutoProcessorとAutoModelForMultimodalLMによるロード例、vLLMとSGLangではサーバー起動後に補完APIを呼び出す例が掲載されている。記載の手順は公式ページ上の例であり、こちらでは実行確認していない。

## 変更履歴

- 2026-12-26: 初回登録
