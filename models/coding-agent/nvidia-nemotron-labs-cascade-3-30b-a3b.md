---
name: "NVIDIA Nemotron-Labs Cascade-3-30B-A3B"
genre: "coding-agent"
url: "https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B"
model: "nvidia/Nemotron-Labs-Cascade-3-30B-A3B"
license: "other"
flags: ["unverified"]
risk_notes: "ベンチマーク値はNVIDIAのモデルカードに掲載された評価結果で、独立実測ではありません。評価条件はカード記載の範囲に限られます。"
downloads: 1392
likes: 191
created: "2026-12-18"
updated: "2026-12-19"
type: "model"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/AgentSparko/status/2134188077488779472"]
fetched_at: "2026-12-19T16:18:02Z"
---

# NVIDIA Nemotron-Labs Cascade-3-30B-A3B

## 出来ること

- NVIDIAのモデルカードは、Cascade-3をエージェント型コーディング向けの30B MoEモデル（約3B活性化パラメータ）として説明しています。カード掲載のベンチマークでは複数のコーディング・エージェント評価結果を示しています。これらはカード記載の評価結果であり、独立実測ではありません。

## 目的・背景

- カードによると、ソフトウェア開発、ターミナル操作、フロントエンド、サイバーセキュリティ、3D制作にまたがる約100万の環境・タスクを用い、Cascade RLとmulti-domain on-policy distillation（MOPD）で後学習されています。

## 収録ファイル

- モデルカードのFilesタブに重み等のファイルが掲載されています。モデルカードはOpenMDW License Agreement version 1.1での公開と記載しています。利用条件は同ライセンスを確認してください。

## 実行条件

- モデルカードのvLLM手順はvllm>=0.25.1、Hugging Face CLI、GPU 1基を指定し、bfloat16、最大コンテキスト長1,048,576などの設定でサーバーを起動します。必要な実メモリや実機での動作はここでは確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのQuick StartではTransformersのAutoTokenizerとapply_chat_templateで会話プロンプトを作成する例を掲載しています。vLLMの例では `hf download` で推論パーサーを取得し、`vllm serve` を起動してOpenAI互換の `http://localhost:8000/v1` エンドポイントを公開します。詳細な引数はモデルカードのvLLM Setupを参照してください。

## 変更履歴

- 2026-12-19: 初回登録
