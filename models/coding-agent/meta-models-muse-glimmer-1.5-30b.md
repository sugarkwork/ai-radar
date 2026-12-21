---
name: "Muse Glimmer 1.5 30B"
genre: "coding-agent"
url: "https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B"
model: "meta-models/Muse-Glimmer-1.5-30B"
license: "apache-2.0"
downloads: 14907
likes: 1119
created: "2026-12-10"
updated: "2026-12-18"
flags: ["unverified"]
risk_notes: "機能・性能の説明はMetaによるもので、独立した実機評価ではない。GETTING_STARTED.mdは上流エンジンへのネイティブ対応前の暫定手順とし、対応が入るまでは最適な速度を期待しないよう記載している。日本語を含む自然言語の対応範囲は一次資料で確認できない。"
type: "model"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/lxd87257936/status/2134543321246658745"]
fetched_at: "2026-12-21T04:12:46Z"
---

# Muse Glimmer 1.5 30B

## 出来ること

- Metaのモデルカードは、約29.6Bパラメータのdense causal transformerと知覚エンコーダを持つモデルと説明している。テキスト・画像・動画を入力し、テキストを出力する。コンテキスト長は1M+と記載され、エージェント作業、コーディング、ツール利用、マルチモーダル処理を用途として挙げている。音声入出力には対応しない。記載された機能・性能はMetaによる説明で、独立評価ではない。

## 目的・背景

- Metaはエージェントおよびコーディング用途とローカル実行を意識して設計したモデルと説明している。量子化認識蒸留とspeculative decodingによる推論高速化を主張し、量子化方式としてINT4とNVFP4を案内している。速度や品質はハードウェア、実行エンジン、設定に依存する。

## 収録ファイル

- このリポジトリはBF16 safetensorsのモデル重みを配布し、モデルカードにApache 2.0と記載している。モデルカードのReleased ArtifactsにはBF16重み、INT4・NVFP4量子化重み、DFlash-2 drafter heads、画像認識エンコーダが挙げられているが、すべてがこのリポジトリ内に収録されているという意味ではない。GETTING_STARTED.mdは用途別に別リポジトリを案内している。

## 実行条件

- 公式ページにはTransformers、vLLM、SGLang、Docker Model Runnerの利用例がある。GETTING_STARTED.mdに記載されたBF16モデルとdrafterのサイズは合計59.6 GB + 5.5 GB。必要環境は形式、実行エンジン、ハードウェアにより異なる。同ガイドは暫定手順であり、上流エンジンにネイティブ対応が入るまでは最適速度を期待しないよう記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式ページのTransformers例は `pip install -U transformers accelerate` の後、`AutoProcessor.from_pretrained("meta-models/Muse-Glimmer-1.5-30B")` と `AutoModelForMultimodalLM.from_pretrained("meta-models/Muse-Glimmer-1.5-30B", device_map="auto")` で読み込み、`processor.apply_chat_template(...)` と `model.generate(**inputs, max_new_tokens=256)` を使う。vLLM例は `pip install vllm` の後に `vllm serve "meta-models/Muse-Glimmer-1.5-30B"` を実行する。いずれも公式ページ掲載の手順で、実行確認はしていない。

## 変更履歴

- 2026-12-21: 初回登録
