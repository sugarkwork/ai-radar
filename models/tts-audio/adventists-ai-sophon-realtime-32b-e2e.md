---
name: "Sophon-Realtime-32B-E2E"
genre: "tts-audio"
url: "https://huggingface.co/adventists-ai/Sophon-Realtime-32B-E2E"
model: "adventists-ai/Sophon-Realtime-32B-E2E"
license: "apache-2.0"
downloads: 368
likes: 10
created: "2026-11-08"
updated: "2026-12-03"
flags: ["unverified"]
risk_notes: "公式ページの説明と作者による測定・性能主張を記載。こちらでは実機での動作や性能を独立検証していない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2120352082209247537"]
fetched_at: "2026-12-15T08:11:41Z"
---

# Sophon-Realtime-32B-E2E

## 出来ること

- 作者の説明では、音声を聞いて発話の終了を判断し、音声タグ付きの返答を作成して音声で返す全二重対話モデル。E2Eビルドは返答を生成中に話者モデルが連続音声ベクトルを生成し、デコーダーとボコーダーで24 kHz音声にする。笑い、咳、ため息、呼吸、強調を含む音声出力に対応すると説明されている。対応言語は中国語・英語。

## 目的・背景

- Sophon-Realtime v1ファミリーのE2Eビルド。公式モデルページによれば、32Bの対話モデルと約350Mパラメータの話者モデルなどで構成され、全体を80 GB GPU 1枚で動かす設計。作者はH100でのレイテンシ・同時利用数と音声表現のベンチマーク値を公開しているが、これらは作者の測定結果。

## 収録ファイル

- モデルページの説明では、`base/`に32B対話モデル、`adapters/tag/`に音声タグ用reply LoRA、`talker220/`に話者モデル、`e2/`にデコーダーとHiFTボコーダー、`voices/`に既定音声を収録。公式ページでは自作エンジン用とvLLM-Omni用で取得するファイルが異なると説明されている。

## 実行条件

- 作者のデプロイ文書による条件はLinux、NVIDIAドライバー580以上、Python 3.10以上、CUDA MPS、およそ70 GBのGPUメモリを使う80 GB GPU 1枚、およそ75 GBのディスク容量。公式文書ではMPSなしでも起動するが、GPU処理が交互になり遅延と同時利用性能が低下すると説明。

対応言語: E2Eビルドの入出力言語は中国語・英語と公式モデルページに記載。（出典: https://huggingface.co/adventists-ai/Sophon-Realtime-32B-E2E）
日本語対応: E2Eビルドの対応言語として公式ページが列挙するのは中国語・英語。日本語対応の記載は確認できず、この資料だけでは対応の有無を確定できない。（出典: https://huggingface.co/adventists-ai/Sophon-Realtime-32B-E2E）

## 使い方

- 作者の公式手順（自研エンジン）: `git clone https://github.com/adventists-ai/sophon-realtime` → `cd sophon-realtime` → `bash scripts/install.sh` → `SOPHON_MODEL_DIR=$PWD/Sophon-Realtime-32B-E2E GPU=0 bash scripts/start.sh`。起動後 `http://<server>:8000/` を開く。インストールスクリプトは仮想環境を2つ作成しモデルをダウンロードすると記載。重みを既に用意した場合の手順やWebSocket `/ws` の利用方法は公式デプロイ文書を参照。

## 変更履歴

- 2026-12-15: 初回登録
