---
name: "LLM-jp-Live-v1"
genre: "tts-audio"
url: "https://huggingface.co/llm-jp/llm-jp-live-v1"
model: "llm-jp/llm-jp-live-v1"
license: "apache-2.0"
downloads: 139
likes: 6
created: "2026-12-18"
updated: "2026-12-24"
flags: ["unverified"]
risk_notes: "公式READMEでは試作段階であり、不自然または事実と異なる応答があり得ると説明されています。公式の評価結果は公開元による評価で、独立した実機検証ではありません。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2136978527581016129"]
fetched_at: "2026-12-27T09:29:47.871533+00:00"
---

# LLM-jp-Live-v1

## 出来ること

- 日本語の同時双方向音声対話モデル。ユーザーの音声を聞きながら、テキストと音声を生成します。公式説明では、相づち、割り込み時に発話を止めること、相手が黙った後に話し直すことに対応します。

## 目的・背景

- LLM-jp-4-8B-Instructを土台に、日本語の言語処理能力を音声対話で活用することを目指したモデルです。公開元は、音声理解、複数ターン対話、音声生成、同時双方向対話の段階的学習を説明しています。

## 収録ファイル

- モデルリポジトリには、学習部分の重み model.safetensors（約9.6億パラメータ、BF16、約1.9 GB）と config.json が含まれます。LLM-jp-4-8B-Instruct、Whisper large-v3、Mimiの重みは含まれず、初回実行時に推論コードが取得します。

## 実行条件

- 公式README記載の条件はLinux、メモリ24 GB以上のNVIDIA GPU、Python 3.12です。NVIDIA H200とRTX A5000（24 GB）で動作確認した旨が記載されています。初回は約23 GBのディスク容量が必要です。

対応言語: 日本語の音声対話モデルとして説明されている。公式資料で確認できた対応言語は日本語。（出典: https://huggingface.co/llm-jp/llm-jp-live-v1）
日本語対応: 日本語の音声による同時双方向対話に対応すると説明。日本語以外の対応は確認できず不明。（出典: https://huggingface.co/llm-jp/llm-jp-live-v1）

## 使い方

- 公式READMEの手順: `git clone https://github.com/llm-jp/llm-jp-live-v1.git`、`cd llm-jp-live-v1`、`pip install -e .`。続けて `python -m llmjp_live.server --hf-repo llm-jp/llm-jp-live-v1` を実行し、ブラウザで `http://localhost:8998` を開いてマイクを許可します。録音音声で試す場合は `python -m llmjp_live.offline --hf-repo llm-jp/llm-jp-live-v1 --input user.wav --output out.wav`。

## 変更履歴

- 2026-12-27: 初回登録
