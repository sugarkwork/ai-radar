---
name: "Qwen3.5-4B"
genre: "model-serving"
url: "https://huggingface.co/Qwen/Qwen3.5-4B"
model: "Qwen/Qwen3.5-4B"
license: "apache-2.0"
downloads: 3496219
likes: 1395
created: "2026-02-27"
updated: "2026-03-02"
flags: []
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122544017854357908"]
fetched_at: "2026-12-22T14:10:37.258076+00:00"
---

# Qwen3.5-4B

## 出来ること

- 画像とテキストを入力してテキストを生成する、Qwen公式の事後学習済みモデル。画像の説明や質問への回答、テキスト対話に利用できる。公式READMEには推論APIの起動例とツール呼び出しの設定例がある。

## 目的・背景

- 視覚エンコーダーを備えた因果言語モデル。公式READMEでは言語モデルを4B、32層と説明し、Gated DeltaNetとGated Attentionを組み合わせている。MMFlashの配布物とは別のモデル本体。

## 収録ファイル

- 公式モデルカードによると、Hugging Face Transformers形式の学習済み重みと設定ファイルを収録。重みはSafetensors形式。READMEのライセンス表記はApache-2.0。

## 実行条件

- Transformersとaccelerateを使う読み込み例、およびvLLM、SGLangなどのサーバー起動例がある。READMEでは最新の推論フレームワークを推奨。ネイティブのコンテキスト長は262,144トークンとされ、メモリ不足時は短縮を案内。OS別の動作保証や必要VRAMの下限は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformers環境で `from transformers import pipeline` を読み込み、`pipe = pipeline("image-text-to-text", model="Qwen/Qwen3.5-4B")` を作成する。画像URLを含むimage要素とtext要素をuserメッセージにまとめ、`pipe(text=messages)` に渡す。APIとして使う場合はvLLMを導入し、`vllm serve "Qwen/Qwen3.5-4B"` で起動する。公式例では `/v1/chat/completions` にリクエストを送る。

## 変更履歴

- 2026-12-22: 初回登録
