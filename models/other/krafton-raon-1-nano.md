---
name: "Raon-1 nano"
genre: "other"
url: "https://huggingface.co/KRAFTON/Raon-1-nano"
model: "KRAFTON/Raon-1-nano"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "Transformersの例はPython 3.12、PyTorch 2.13.0/CUDA 13.0、Transformers 5.16.1、Accelerate 1.15.0を記載。vLLMの例はNVIDIA B300 1基を対象とする。必要メモリなど、これら以外の環境での実用性は未確認。カード中の比較ベンチマークには非公開の社内評価が含まれる。"
downloads: 6213
likes: 181
created: "2026-10-29"
updated: "2026-11-27"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Krafton_AI/status/2120520399322861960"]
fetched_at: "2026-12-15T08:00:00Z"
---

# Raon-1 nano

## 出来ること

- KRAFTONのモデルカードでは、Raon-1 nanoを指示追従、会話文脈の維持、ツール呼び出し向けの韓国語・英語対応モデルと説明している。密モデルで、主モデルは合計3.1Bパラメータ（うち層ごとの埋め込みが1.5B）、チェックポイントにはMTPモジュール55Mを含む。最大262,144トークンのコンテキスト長を掲げる。これらの機能・性能の記述は配布元による説明で、独立評価ではない。

## 目的・背景

- カードによると、Raon-1 nanoはRaon-1 mini preview（30B-A4B）からMoE-to-Denseの枝刈り・知識蒸留を経て作られ、3Tトークンの継続事前学習後にSFT、OPD、RLを行った。韓国語・英語での会話、指示追従、ツール使用とオンデバイス展開を想定している。

## 収録ファイル

- モデルカードにはSafetensorsの重みシャード、構成・トークナイザー設定、チャットテンプレート、独自実装ファイルが掲載されている。配布元はApache License 2.0と表示している。GGUF、MLX、LiteRT-LM形式はカードから別モデル配布先として案内されている。

## 実行条件

- 公式カードのTransformers例はPython 3.12、環境に合ったPyTorch、Transformers 5.16.1、Accelerate 1.15.0を指定し、独自コードを使うためtrust_remote_code=Trueを設定する。vLLM例はPython 3.12とKRAFTONのvLLM raonブランチを使用し、NVIDIA B300 1基のBF16構成を対象としている。カードは他にllama.cpp、MLX、LiteRT-LMでの利用も案内する。実行環境ごとの必要メモリ等は確認できていない。

対応言語: モデルカード上の対応言語は韓国語と英語。（出典: https://huggingface.co/KRAFTON/Raon-1-nano）
日本語対応: 日本語対応の記載は確認できず、対応可否は不明。カードは韓国語・英語での学習・対応を記載している。（出典: https://huggingface.co/KRAFTON/Raon-1-nano）

## 使い方

- 公式カードのTransformers手順は、transformersとaccelerateを導入し、AutoTokenizer.from_pretrainedとAutoModelForCausalLM.from_pretrainedでKRAFTON/Raon-1-nanoをtrust_remote_code=Trueで読み込む。messagesをtokenizer.apply_chat_templateに渡して入力を作り、model.generateで生成する。vLLMではカード記載のKRAFTON vLLM raonブランチを導入し、vllm serve KRAFTON/Raon-1-nanoを起動してOpenAI互換のchat/completionsエンドポイントにリクエストする。カード推奨の一般用途設定はtemperature 0.1、presence_penalty 1.5、agentic/code設定はtemperature 1.0、presence_penalty 0.0。thinkingは既定で有効で、出力トークン上限にはthinkingと回答の両方が含まれる。

## 変更履歴

- 2026-12-15: 初回登録
