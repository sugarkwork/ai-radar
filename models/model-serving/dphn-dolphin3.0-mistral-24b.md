---
name: "Dolphin 3.0 Mistral 24B"
genre: "model-serving"
url: "https://huggingface.co/dphn/Dolphin3.0-Mistral-24B"
model: "dphn/Dolphin3.0-Mistral-24B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿にある無料API提供と128Kコンテキストは、このモデルの公式資料では確認できません。公式ページ上ではInference Provider未配備です。"
downloads: 1174
likes: 112
created: "2025-02-02"
updated: "2026-11-21"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/SolhawkGo/status/2131252624481734719"]
fetched_at: "2026-12-27T21:15:12Z"
---

# Dolphin 3.0 Mistral 24B

## 出来ること

- 公式モデルカードは、汎用の指示追従モデルとして、コーディング、数学、エージェント用途、function calling、一般用途を想定すると説明しています。これは作者側の説明で、評価欄はTBDです。

## 目的・背景

- モデルカードでは、システムプロンプトやアラインメントを利用者が設定できるローカルモデルを目指すと説明しています。データ管理などの効果は作者側の説明で、独立に検証された結果ではありません。

## 収録ファイル

- Hugging Face上でSafetensors形式、24Bパラメータ、BF16と表示されています。GGUF量子化版へのリンクもモデルカードにあります。

## 実行条件

- 公式ページにはTransformers、vLLM、SGLang、Docker Model Runnerなどの利用例があります。Transformers例では`transformers`と`accelerate`、vLLM例では`vllm`のインストールを案内しています。必要なGPUメモリや対応OSの確定値は記載を確認できません。

対応言語: モデルカードのメタデータは英語（en）を掲示。利用可能な自然言語の範囲を網羅的に明記した記載は確認できない。（出典: https://huggingface.co/dphn/Dolphin3.0-Mistral-24B/blob/main/README.md）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードにはTransformersのpipeline例と、vLLMまたはSGLangでサーバーを起動してOpenAI互換のChat Completions APIへリクエストする例があります。チャットテンプレートはChatMLと記載されています。カード記載のOllama手順は`cognitivecomputations`配下のModelfileを参照するため、このモデルIDとの一致や手順の現行動作は未確認です。

## 変更履歴

- 2026-12-27: 初回登録
