---
name: "Olala-v1.0-mini-7A1B"
genre: "other"
url: "https://huggingface.co/OVHaiLLM/Olala-v1.0-mini-7A1B"
model: "OVHaiLLM/Olala-v1.0-mini-7A1B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "Qwantの速度・資源削減は提供元による導入報告で、独立検証は未確認。一般的な推論エンジンの最新版での互換性は保証されず、公式カードは専用forkを指定している。"
downloads: 6736
likes: 169
created: "2026-10-30"
updated: "2026-12-09"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123423551873294770"]
fetched_at: "2026-12-25T03:49:58Z"
---

# Olala-v1.0-mini-7A1B

## 出来ること

- テキストの対話、指示への応答、推論、ツール呼び出し向けの学習済みモデル。総6.8B、トークン当たり約1Bのパラメータを使用し、入力と出力の合計で32Kトークンを扱う。

## 目的・背景

- OVHai LLMがMamba-3、Attention、MoEを組み合わせて設計。公式発表によるとQwantのFlash Answersに採用され、従来モデルより回答が20%高速、運用コストは約3分の1になった。これは当該導入環境での提供元報告。

## 収録ファイル

- Hugging Faceの対象リポジトリでモデル重み、設定、トークナイザー、モデル実装、モデルカードを配布。GGUF量子化版は同作者の別リポジトリで配布されている。Apache 2.0。再配布時はNOTICEを保持する。

## 実行条件

- 公式カードはTransformers 5.8系、PyTorch、Accelerate、Einopsを案内。LinuxのvLLM運用例はNVIDIA GPU 24GB以上、Python 3.12、公式vLLM forkを使用。GGUFは公式llama.cpp forkが必要。OVHcloudは8GB GPUでの動作を報告しているが、必要メモリは形式やコンテキスト設定によって異なる。

対応言語: テキストモデルの事前学習言語として英語、アラビア語、中国語、日本語、韓国語などを明記。言語別の性能は一様ではない。（出典: https://huggingface.co/OVHaiLLM/Olala-v1.0-mini-7A1B）
日本語対応: 日本語は事前学習対象に明記。作者は英語と主要欧州言語以外の理解が学習言語構成から期待されるより弱いと注意している。（出典: https://huggingface.co/OVHaiLLM/Olala-v1.0-mini-7A1B）

## 使い方

- 公式カードのTransformers例ではAutoTokenizerとAutoModelForCausalLMを対象IDから読み込み、apply_chat_templateで入力を整形し、use_cache=Trueで生成する。trust_remote_code=Trueを使用するため、実行前にリポジトリのコードを確認する。vLLMでは指定forkを導入し、Mambaのキャッシュをfloat32に設定する。

## 変更履歴

- 2026-12-25: 初回登録
