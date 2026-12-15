---
name: "Dark-Frost-35B-NVFP4"
genre: "model-serving"
url: "https://huggingface.co/Blackfrost-AI/Dark-Frost-35B-NVFP4"
model: "Blackfrost-AI/Dark-Frost-35B-NVFP4"
license: "apache-2.0"
downloads: 286
likes: 5
created: "2026-12-06"
updated: "2026-12-07"
flags: ["unverified"]
risk_notes: "性能・ベンチマーク結果および2026-12-07のMTP更新による効果は配布者の記述であり、独立した再現確認はしていない。配布者はモデルを実験的と明記している。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Blackfrost_AI/status/2129991675598831897"]
fetched_at: "2026-12-15T07:45:00Z"
---

# Dark-Frost-35B-NVFP4

## 出来ること

- Qwen4-35B-A3BをベースにしたNVFP4量子化モデルとして公開されており、画像・テキスト入力を扱うモデルとしてHugging Face上で分類されています。作者は実験的なLayer-1 PLE調整版と説明しています。

## 目的・背景

- 作者は、調査・OSINTや許可を得たセキュリティ研究などを想定用途として挙げています。また、PLE調整方式を新しい実験的な手法とし、重要な用途で利用する前に管理された環境で十分に評価するよう記載しています。

## 収録ファイル

- 作者の説明では、モデル重み、config/tokenizer/processor、ベンチマーク関連ファイル、SHA256SUMSが含まれます。作者は配布物を重みとベンチマーク資料のみとしており、学習スクリプトや学習資料は含まれないとしています。

## 実行条件

- モデルカードには約46.9 GBの配布サイズと、NVFP4で約28 GiBのGPU重みという作者記載があります。Transformers、vLLM、SGLangでの利用例がありますが、必要なGPU構成や各ライブラリとの互換性は導入環境・バージョンごとに確認してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードにはTransformersのpipelineおよびAutoProcessor/AutoModelForMultimodalLMによる読込例、vLLMのserve起動とcurlによるAPI呼び出し例、SGLangのlaunch_server例があります。例示されたコマンド・依存関係はモデルカードを参照してください。これらの手順は資料の記載を要約したもので、実行検証はしていません。

## 変更履歴

- 2026-12-15: 初回登録
