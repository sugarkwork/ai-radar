---
name: "DeepSeek-V4.1-Flash"
genre: "model-serving"
url: "https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash"
model: "deepseek-ai/DeepSeek-V4.1-Flash"
license: "mit"
downloads: 828343
likes: 5243
created: "2026-09-10"
updated: "2026-10-16"
flags: ["unverified"]
risk_notes: "投稿本文にある5060 Ti 16GB×2・RAM 64GBでの実行報告は「1TBの部」のモデル群に関するもので、4TBの部に挙げられたDeepSeek V4.1 Flashの動作を確認した報告ではない。このモデルの同環境での動作条件・速度は未確認。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2132085758005809258"]
fetched_at: "2026-12-27T01:09:28Z"
---

# DeepSeek-V4.1-Flash

## 出来ること

- 公式モデルカードでは、画像とテキストを入力し、テキストを生成するマルチモーダルMoEモデルと説明されています。コンテキスト長は最大100万トークンと記載されています。

## 目的・背景

- DeepSeekが公開したV4.1系モデルです。モデルカードによると、バックボーンは552Bパラメータで、入力時に8B、デコード時に16Bを活性化する設計です。

## 収録ファイル

- Hugging Faceの公式リポジトリにモデル重みと、プロンプト形式を扱うPython参照実装が掲載されています。公式カードは重みとリポジトリをMITライセンスとしています。

## 実行条件

- 公式カードにはvLLMおよびSGLangでのサーバー起動例、Docker利用例、ローカル推論用の重み変換・実行手順への案内があります。必要なGPUメモリや、この投稿者の構成での実行可否は公式カード上で確認できませんでした。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードの例では、vLLMをインストールして `vllm serve "deepseek-ai/DeepSeek-V4.1-Flash"` を実行し、OpenAI互換のChat Completions APIへリクエストします。推奨設定としてtemperature 1.0、top_p 0.95または1.0、context_window 1M tokens、max_tokens 256K以上が掲載されています。

## 変更履歴

- 2026-12-27: 初回登録
