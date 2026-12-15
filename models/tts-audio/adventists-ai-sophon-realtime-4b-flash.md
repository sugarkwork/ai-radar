---
name: "Sophon-Realtime-4B-Flash"
genre: "tts-audio"
url: "https://huggingface.co/adventists-ai/Sophon-Realtime-4B-Flash"
model: "adventists-ai/Sophon-Realtime-4B-Flash"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "作者リポジトリのREADMEでは4Bの学習確認はH100での実施と記載されています。約12 GBという値は同READMEのH100測定値で、任意のGPUでの実用・再現性を保証するものではありません。投稿の「Macで実行」はモデルカードでは別途MLXビルドへの案内として記載されています。"
downloads: 2237
likes: 104
created: "2026-11-16"
updated: "2026-12-02"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/BKJinAI/status/2127034987031728221"]
fetched_at: "2026-12-15T08:18:15.673523+00:00"
---

# Sophon-Realtime-4B-Flash

## 出来ること

- 公式モデルカードは、音声を聞きながら応答を準備し、話者の間や割り込みに対応する全二重音声モデルと説明しています。カード記載のFull-Duplex-Bench v1.0 turn-taking値は96.3。これは作者側のベンチマーク報告で、カードには評価条件の説明もあります。4B版はツール呼び出し非対応で、作者は32B版より知識・推論能力が低いとも記載しています。

## 目的・背景

- ローカルでの音声会話、デモ、キャラクター用途、ターンテイキングの研究向けとして作者が案内しています。カードにはFlash版の音声クローニングと、ms-swiftによるLoRA微調整も記載されています。

## 収録ファイル

- モデル配布ページはSafetensors形式と表示しています。

## 実行条件

- モデルカードによるとFlash版は24 GB GPUで約21 GBを使用し、別のMLXビルドは16 GB以上のMac向けです。カードの実行例は公式sophon-realtimeリポジトリのflashディレクトリでinstall.shを実行し、Hugging Faceからモデルを取得してGPU=0 PORT=8000 bash start.shを実行します。微調整ガイドは4B向けに24 GB GPUで十分とし、H100上で約12 GB使用した測定を記載しています。

対応言語: モデルカードは日常会話で利用可能な言語として中国語、英語、フランス語、スペイン語、イタリア語、ドイツ語、日本語を列挙。（出典: https://huggingface.co/adventists-ai/Sophon-Realtime-4B-Flash）
日本語対応: 日本語はFlashビルドで日常会話に利用可能とモデルカードが記載。（出典: https://huggingface.co/adventists-ai/Sophon-Realtime-4B-Flash）

## 使い方

- モデルカード掲載のローカル起動例：git clone https://github.com/adventists-ai/sophon-realtime && cd sophon-realtime/flash && bash install.sh、hf download adventists-ai/Sophon-Realtime-4B-Flash --local-dir ./model、GPU=0 PORT=8000 bash start.sh。微調整ガイドでは、DuplexJev-4B-Paraを基盤に4B用tag LoRAをms-swiftで継続学習し、sophon_swift.mergeでCPU上でマージしてから、MODEL_DIRを指定してFlashサーバーを起動する手順を掲載しています。手順の詳細は https://github.com/adventists-ai/sophon-realtime/blob/main/finetune/README.md の「7. 4B builds」を参照してください。

## 変更履歴

- 2026-12-15: 初回登録
