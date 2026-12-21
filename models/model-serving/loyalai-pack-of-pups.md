---
name: "Pack of Pups"
genre: "model-serving"
url: "https://huggingface.co/LoyalAI/Pack-of-Pups"
model: "LoyalAI/Pack-of-Pups"
license: "apache-2.0"
downloads: 757
likes: 156
created: "2026-12-17"
updated: "2026-12-19"
flags: ["unverified"]
risk_notes: "ベンチマーク値は作者の記載で、独立検証ではありません。モデルカードによると値は最初のチェックポイントのもので、factuality更新後には再計測されていません。記載手順の実用性・再現性は未確認です。"
type: "model"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/ai_hakase_/status/2134788694942880179"]
fetched_at: "2026-12-21T01:44:21Z"
---

# Pack of Pups

## 出来ること

- 公式モデルカードは、Pack of Pupsをテキスト入出力の35B三値Mixture of Expertsモデルと説明しています。各層に256のexpertがあり、トークンごとに8つを有効化すると記載。ツール呼び出しにも対応すると作者は説明しています。

## 目的・背景

- 作者は、ローカルAIや個人アシスタントでの利用を想定し、指示追従やツール利用などを目的に開発したと説明しています。モデルカード掲載のベンチマークは初期チェックポイントの結果で、factuality更新後には再計測されていません。

## 収録ファイル

- モデルカードによると、ダウンロード全体はtokenizerとchat templateを含め16.05 GB。重みの展開後はvLLMで読み込める16-bit形式となり、ダウンロード容量とは別に約112 GBの空きディスクが必要です。

## 実行条件

- モデルカードに記載された手順では、`hf` CLI、Pythonパッケージ`torch`・`numpy`・`safetensors`、vLLMを使用します。作者はvLLM 0.35.0をH200 1台で使用したと記載。展開はCPUで実行でき、GPU利用時は`--device cuda`を追加すると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の手順: `hf download LoyalAI/Pack-of-Pups --local-dir Pack-of-Pups`で取得し、`pip install torch numpy safetensors`の後に`python Pack-of-Pups/unpack.py ./Pack-of-Pups-bf16`で展開。続いてモデルカード記載の引数を付けて`vllm serve ./Pack-of-Pups-bf16`を起動し、`http://127.0.0.1:8000/v1`のOpenAI互換APIを呼び出します。推奨設定としてtemperature 1.0、top-p 0.95、top-k 20、min-p 0を記載。thinkingは既定で有効で、無効化には`chat_template_kwargs`の`enable_thinking`をfalseにする例があります。

## 変更履歴

- 2026-12-21: 初回登録
