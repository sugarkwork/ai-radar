---
name: "OrcaRouter Qwen4-35B-A3B-abliterated"
genre: "model-serving"
url: "https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated"
model: "orcarouter/Qwen4-35B-A3B-abliterated"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "拒否率・過剰拒否率・一般能力に関する数値は配布者による評価報告で、カード記載の限定されたプロンプト集合、単純なルールベース判定などの条件に基づく。コーディング、エージェント、長文脈、視覚、MTP推測デコードは未測定とカードに記載。記載手順の実用性・再現性は独立確認していない。ローカル実行にはBF16重み113.7 GBに加えて実行環境等が必要だが、最低VRAM要件はカードから確定できない。"
downloads: 2645
likes: 160
created: "2026-12-04"
updated: "2026-12-09"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/OrcaRouter/status/2129817976018964660"]
fetched_at: "2026-12-15T07:38:59.201791+00:00"
---

# OrcaRouter Qwen4-35B-A3B-abliterated

## 出来ること

- 配布者の説明では、Qwen4-35B-A3Bを基に拒否関連の重みを編集したBF16モデル。モデルカードにはTransformersでの生成、vLLM/SGLangによるサーバー提供とOpenAI互換APIの呼び出し手順がある。

## 目的・背景

- 配布者は拒否機構の研究、安全性評価、レッドチーム、頑健性評価を用途として挙げ、基盤モデルより安全上のガードレールが大幅に弱いと説明している。利用時には追加の安全対策が必要との注意も記載されている。

## 収録ファイル

- モデルカード記載ではBF16 safetensors、33 shard、合計113.7 GB。元モデルの配置・ファイル形式と同じで、tokenizer-compatサブフォルダーも利用例に登場する。

## 実行条件

- カード記載のTransformers手順は transformers 5.26以降でqwen4_moeをネイティブ対応とし、accelerate、PyTorch、BF16対応環境を使う。vLLM評価例はQwen4専用day-0コンテナを使い、H200 1基で実施したと配布者が報告。これらの手順が他構成で再現するかは未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformers例はAutoTokenizer.from_pretrainedでtokenizer-compatを指定し、AutoModelForCausalLM.from_pretrainedでBF16モデルを読み込み、チャットテンプレートを適用してgenerateする。vLLM例はモデルをダウンロード後、Qwen4用vLLMコンテナでvllm serve相当のサーバーを起動し、OpenAI互換APIへ問い合わせる。具体的なコードと起動引数はモデルカードを参照。

## 変更履歴

- 2026-12-15: 初回登録
