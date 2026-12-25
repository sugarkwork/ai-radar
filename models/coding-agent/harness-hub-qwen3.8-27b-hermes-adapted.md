---
name: "Qwen3.8-27B-hermes-adapted"
genre: "coding-agent"
url: "https://huggingface.co/harness-hub/Qwen3.8-27B-hermes-adapted"
model: "harness-hub/Qwen3.8-27B-hermes-adapted"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "評価値は配布者の報告。SWE-bench Proの評価軌跡は51件中3件のみ保存され、全件の採点結果と区別が必要。GGUF版は再評価されていない。OS別の対応条件と推論時の最低GPUメモリはモデルカードに明記されていない。"
downloads: 845
likes: 80
created: "2026-11-16"
updated: "2026-11-27"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2123598465523384741"]
fetched_at: "2026-12-25T08:47:37Z"
---

# Qwen3.8-27B-hermes-adapted

## 出来ること

- Qwen/Qwen3.8-27Bに適用するLoRAアダプター。Hermes Agent経由のソフトウェア修正やターミナル操作向けに強化学習されている。配布者の評価では、思考モードを無効にした条件でSWE-bench Proの難問51件が29.4%から43.1%、Terminal-Bench 2.1の比較対象85件が44.7%から58.8%になった。各課題1試行、最大100ステップ、文脈長131,072トークンの条件での結果。

## 目的・背景

- Hermes Agentのツール利用に合わせて基盤モデルを調整する目的の配布物。AsyncGRPOとLoRAを使用した160ステップ時点のチェックポイント。配布者は、思考モード無効時の比較で、両モデルが解けた課題におけるターン数の中央値がSWE-bench Proで59から22、Terminal-Bench 2.1で21から8になったと報告している。異なるハーネスや評価条件での性能はこの数値から判断できない。

## 収録ファイル

- adapter_model.safetensors（638 MB）、adapter_config.json、chat_template.jinja、tokenizer.json、tokenizer_config.json、README.mdなど。基盤モデルの全重みは別途必要。GGUF版アダプターは別リポジトリで配布されている。

## 実行条件

- Qwen/Qwen3.8-27Bと、LoRAを読み込めるvLLMまたはPEFTを使用する。カードではマージ済み重みをtransformers serveで起動する方法も案内している。Hermes Agentには最低64,000トークンの文脈長が必要とされる。BF16マージ済みモデルは約54 GB。評価はテキストのみで、画像エンコーダーは配信していない。ライセンス表示はApache-2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの手順では、vLLMをLoRA有効、最大ランク32、qwen3_xmlツールパーサー、思考モード無効で起動する。Hermes Agentの ~/.hermes/config.yaml に provider: custom、default: qwen3.8-hermes、base_url: http://localhost:8000/v1 をモデル設定として指定する。PEFTで基盤モデルにマージして保存する手順も掲載されている。

## 変更履歴

- 2026-12-25: 初回登録
