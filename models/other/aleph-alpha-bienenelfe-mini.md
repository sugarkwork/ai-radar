---
name: "Bienenelfe-Mini"
genre: "other"
url: "https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini"
model: "Aleph-Alpha/Bienenelfe-Mini"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "配布元は本番利用・AIシステムへの組み込み・意思決定支援への使用を推奨していない。Apache 2.0の対象は当該リポジトリの重みと設定ファイル。GGUF版は別リポジトリ。"
downloads: 5450
likes: 193
created: "2026-11-24"
updated: "2026-12-18"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133549777962885385"]
fetched_at: "2026-12-25T03:06:33Z"
---

# Bienenelfe-Mini

## 出来ること

- 英語・ドイツ語のテキスト生成、推論モード、ツール呼び出しに対応すると配布元は説明。RAG、コード生成、MoEの解析や追加学習の研究に利用できる。ネイティブ文脈長は262,144トークン。最大1,048,576まで処理可能とされるが、複雑な課題では品質低下の可能性がある。

## 目的・背景

- Bienenelfe 1の構造を小規模化した研究用MoE。総11.9B、トークン当たり約0.65Bのアクティブパラメータを持つ。学習段階による挙動の比較や微調整を目的とする。

## 収録ファイル

- RL後のモデル重みと設定、モデルカードを配布。公式カードからBase、SFT、GGUFの各別リポジトリに案内されている。

## 実行条件

- 公式カードによるとFP8重み約12.2GB、ネイティブFP8対応GPUが必要。BF16重み約23.8GB、例としてA100を記載。推論にはaleph-alpha-inferenceのvLLMプラグインを使用する。重み以外にKVキャッシュ等のメモリも必要。

対応言語: テキスト入力・出力はドイツ語と英語。（出典: https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini/raw/main/README.md）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式手順では aleph-alpha-inference>=3 をインストールし、vllm serve Aleph-Alpha/Bienenelfe-Mini に --kv-cache-dtype fp8 --reasoning-parser bienenelfe1 --tool-call-parser bienenelfe1 --enable-auto-tool-choice を指定する。FP8非対応GPUでは --revision rl-step2000-bf16 の指定を案内。OpenAI互換APIはローカルの /v1 を使用する。

## 変更履歴

- 2026-12-25: 初回登録
