---
name: "Gemma 4 31B IT"
genre: "other"
url: "https://huggingface.co/google/gemma-4-31B-it"
model: "google/gemma-4-31B-it"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "RTX 5060 Ti 16GB×2・RAM 64GBでの動作、34〜47 tok/s、VRAM使用量は記事投稿者の報告で、独立実測ではありません。記事のOllama環境と公式モデルカードのTransformers等の手順は別の実行経路です。"
downloads: 4388395
likes: 4533
created: "2026-03-11"
updated: "2026-07-20"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2132085758005809258"]
fetched_at: "2026-12-27T01:02:43.369252+00:00"
---

# Gemma 4 31B IT

## 出来ること

- Googleのモデルカードでは、Gemma 4をテキスト・画像入力とテキスト出力に対応するモデル群として説明しています。31Bは画像理解、動画フレームの分析、文章生成、コード生成、推論、ツール呼び出しに対応すると記載されています。音声入力はE2B・E4B・12Bのみで、31Bの対応としては記載されていません。

## 目的・背景

- Google DeepMindが公開したGemma 4の指示追従版（IT）。記事投稿者は1TB向けモデル一覧の実行例として、Gemma 4 31BをOllamaで試したと報告しています。

## 収録ファイル

- Hugging Faceの公式リポジトリにモデルファイルとモデルカードがあります。モデルカードにはTransformersでのロード例やvLLM・SGLangでのサービング例が掲載されています。

## 実行条件

- 公式モデルカードのTransformers例は `transformers` と `accelerate` のインストール後、`AutoProcessor` と `AutoModelForMultimodalLM` でロードする手順です。記事投稿者はRTX 5060 Ti 16GB×2、RAM 64GBでOllamaを使い、`num_ctx=8192`、`num_predict=400`、temperature 0.7などの条件で試したと記載しています。後者は投稿者の環境報告です。

対応言語: 公式カードはGemma 4が140以上の言語で事前学習され、35以上の言語を out-of-the-box でサポートすると記載。31B固有の言語別一覧は確認できず。（出典: https://huggingface.co/google/gemma-4-31B-it）
日本語対応: 公式カードに日本語を名指しした対応範囲の記載は確認できず。記事投稿者は日本語プロンプトで整った回答を得たと報告しているが、これは投稿者の試用報告。（出典: https://make-profit.net/2026/12/13/genai-lab-193-1tb-local-ai-stock-list-12-of-13-models-run-on-rtx-5060-ti-16gb-x2-ram-64gb-qwen3-8-27b-gemma4-31b-gpt-oss-120b/ ）

## 使い方

- 公式モデルカードにTransformersでの画像・テキスト入力例とvLLM、SGLangでの起動例があります。記事投稿者の実行報告では、日本語プロンプト3種でGemma 4 31Bが34〜47 tok/s、VRAMはGPU 0/1で12.7/11.4GBだったとしています。

## 変更履歴

- 2026-12-27: 初回登録
