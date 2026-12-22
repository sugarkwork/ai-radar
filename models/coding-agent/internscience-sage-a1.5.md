---
name: "Sage-A1.5"
genre: "coding-agent"
url: "https://huggingface.co/InternScience/Sage-A1.5"
model: "InternScience/Sage-A1.5"
license: "apache-2.0"
downloads: 21053
likes: 384
created: "2026-10-15"
updated: "2026-10-22"
flags: ["unverified"]
risk_notes: "投稿本文のSage-S2.1-Flashに関する説明と、確認対象のSage-A1.5は異なるモデルです。投稿に記載された性能値、科学入力形式、推論コスト、RSIの主張はSage-A1.5の根拠として確認できません。モデルカード記載の性能値は配布者の評価報告であり、独立実測ではありません。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2122306643316859034"]
fetched_at: "2026-12-21T23:11:05Z"
---

# Sage-A1.5

## 出来ること

- 配布者のモデルカードでは、長いタスクの分解・実行、サブエージェントへの並列委任、途中経過と証拠の確認、方針の見直し、外部ツール連携を特徴として説明しています。科学・専門分野の推論やコード関連タスクも用途として挙げています。これらは配布者の説明・評価であり、独立した実測結果ではありません。

## 目的・背景

- 技術報告では、単発の問題解決から長時間のタスク実行と科学探索へ広げることを目的とし、エージェントのタスク分担、検証、探索可能な研究成果物を主要な設計要素として説明しています。

## 収録ファイル

- 公式Hugging Faceリポジトリには、Sage-A1.5のHugging Face Transformers形式のモデル重みと設定ファイルが含まれるとREADMEに記載されています。

## 実行条件

- READMEはTransformers、vLLM、SGLangとの互換性を記載し、vLLMまたはSGLangでのサーバー起動例を掲載しています。例ではコンテキスト長262144を指定しています。必要なGPUメモリや推奨ハードウェアの確定条件はここでは確認できません。ライセンス表記はApache-2.0です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEのvLLM例では、`uv venv --python 3.12 --seed --managed-python`で仮想環境を作成し、`uv pip install vllm --torch-backend=auto`で導入した後、`vllm serve InternScience/Sage-A1.5 --port 8000 --max-model-len 262144 --reasoning-parser qwen3 --enable-auto-tool-choice --tool-call-parser qwen3_coder`でサーバーを起動します。READMEにはSGLangの起動例もあります。記載手順は出典上の案内であり、実環境での再現性は未確認です。

## 変更履歴

- 2026-12-22: 初回登録
