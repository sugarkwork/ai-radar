---
name: "edama-petit-0.1-31b-a3b-roleplay-character-lora-kit-ja"
genre: "eval"
url: "https://huggingface.co/StudioYebisu-ship-it/edama-petit-0.1-31b-a3b-roleplay-character-lora-kit-ja"
model: "StudioYebisu-ship-it/edama-petit-0.1-31b-a3b-roleplay-character-lora-kit-ja"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿者のRTX 5060 Ti 16GBでの速度値と20ターン会話評価は、この確認では再現できていない。モデルカード掲載の評価値も配布者による記載で、独立実測ではない。"
downloads: 375
likes: 25
created: "2026-12-22"
updated: "2026-12-23"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/JukaStudiousdev/status/2135932794132111466"]
fetched_at: "2026-12-24T09:28:05.292379+00:00"
---

# edama-petit-0.1-31b-a3b-roleplay-character-lora-kit-ja

## 出来ること

- 日本語キャラクターロールプレイ向けの31Bモデルと、独自の口調データから個別キャラクターLoRAを作成するキットを配布。外付けEngram記憶の編集にも対応するとモデルカードに記載されています。

## 目的・背景

- 配布者は、キャラクターの口調や設定の保持を目的として、モデル本体・LoRA・Engram記憶を組み合わせた構成を説明しています。

## 収録ファイル

- モデルカードによると、BF16モデル、LoRAアダプター、Engram関連ファイル、キャラクターLoRA作成キットを収録。関連する量子化版は別リポジトリとして案内されています。

## 実行条件

- モデルカードには、Transformers、vLLM、SGLangでの利用例があります。LoRA作成はColab手順とローカル用コマンドを掲載。配布者はLoRA作成キットについて16GB以上のVRAMを案内し、量子化やオフロードを使う例も記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのクイックスタートでは、Hugging Face CLIでキットと未編集Engramを取得し、pipでキットをインストール。CSV・Markdown・JSONL等の口調データを変換してLoRAを学習し、必要に応じてEngramEditで記憶パッチを作成する手順が示されています。自作キャラクターには未編集のEngramを使うよう案内されています。手順は配布者の記載に基づき、実用性・再現性は未確認です。

## 変更履歴

- 2026-12-24: 初回登録
