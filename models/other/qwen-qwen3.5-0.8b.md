---
name: "Qwen3.5-0.8B"
genre: "other"
url: "https://huggingface.co/Qwen/Qwen3.5-0.8B"
model: "Qwen/Qwen3.5-0.8B"
license: "apache-2.0"
downloads: 1774335
likes: 889
created: "2026-02-28"
updated: "2026-03-02"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2121501642046546368"]
fetched_at: "2026-12-15T06:58:21.712329+00:00"
---

# Qwen3.5-0.8B

## 出来ること

- Qwen公式モデルカードでは、画像と言語を扱うモデルとして説明されている。画像を含む入力例と、Transformersを使った推論例が掲載されている。モデル提供者は、試作、タスク固有のファインチューニング、研究・開発用途を想定用途として挙げている。

## 目的・背景

- Qwen公式モデルカードによると、対象は事前学習・事後学習済みの0.8Bパラメータモデル。提供者は、パラメータ規模を踏まえた想定用途として試作、タスク固有のファインチューニング、研究・開発を記載している。

## 収録ファイル

- リポジトリにはHugging Face Transformers形式のモデルウェイトと設定ファイルが含まれる。リポジトリ上のライセンス表示はApache-2.0。

## 実行条件

- 公式モデルカードはTransformers、vLLM、SGLang、KTransformersとの互換性を記載。カードのQuickstartではQwen3.5の既定コンテキスト長を262,144トークンとし、OOM時はコンテキスト長を下げるよう案内している。SGLangおよびvLLMについてはmain/nightly版を必要とする記載があり、各ランタイムの導入方法もモデルカードを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformersの例では、`pipeline("image-text-to-text", model="Qwen/Qwen3.5-0.8B")`を作成し、画像URLと質問文を入力して実行する。モデルを直接ロードする例として`AutoProcessor.from_pretrained`と`AutoModelForMultimodalLM.from_pretrained`も掲載。vLLMの例は`vllm serve Qwen/Qwen3.5-0.8B`でサーバーを起動する。依存パッケージや対応バージョンなどの詳細は公式モデルカードのQuickstartを確認。

## 変更履歴

- 2026-12-15: 初回登録
