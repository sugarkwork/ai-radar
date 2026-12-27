---
name: "Clairvoyance-2b"
genre: "eval"
url: "https://huggingface.co/sumergoconicio/Clairvoyance-2b"
model: "sumergoconicio/Clairvoyance-2b"
license: "other"
downloads: 5681
likes: 3
created: "2026-12-08"
updated: "2026-12-19"
flags: ["unverified"]
risk_notes: "WERおよび既存出力の一致性は配布者が掲載した評価結果で、独立検証は未確認。音声の学習・評価は英語音声に基づく。日本語音声への対応は確認できない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131106927589703782"]
fetched_at: "2026-12-27T23:36:27Z"
---

# Clairvoyance-2b

## 出来ること

- 配布元の説明では、テキスト・画像・動画・16 kHz音声を入力し、テキストを出力する2.04Bのマルチモーダルモデル。音声入力による文字起こしに対応し、音声波形の生成には対応しないと記載されている。

## 目的・背景

- 配布者の説明では、LiquidAI/LFM3-VL-2Bの言語・視覚重みとLiquidAI/LFM3-Omni-2B由来の音声入力Conformerを固定し、音声プロジェクターの6テンソル（5,772,800パラメータ、モデル全体の0.28%と説明）をVoxPopuli音声で学習した。既存出力のビット一致やベンチマーク値も配布者の報告であり、独立検証ではない。

## 収録ファイル

- 配布元ページにはBF16 Safetensors、F16/Q8_0 GGUF、Q8F16/Q8 ONNX、BF16/8-bit MLXの各ファイル群と、プロジェクター重み・LoRA群が記載されている。

## 実行条件

- 配布元のTransformers例はtrust_remote_code=True、BF16、device_map="auto"を使用し、16 kHz mono音声を入力する。GGUFはllama.cpp、ONNXはONNX Runtime、MLXはApple Silicon向けとして案内されている。MLX例にはmlx-vlm>=0.8.4とmlx-audioが記載されている。具体的な必要メモリや全環境での互換性は確認できない。

対応言語: モデルカードは音声アラインメントに英語および訛りのある欧州議会音声を用いたと説明し、QuickstartのASR指示も英語。音声入力で他言語が使えるかは資料から確認できない。（出典: https://huggingface.co/sumergoconicio/Clairvoyance-2b）
日本語対応: 日本語音声入力・文字起こしへの対応はモデルカードで確認できない。記載された音声学習・評価範囲は英語音声であり、日本語非対応を明示する記述も確認できないため、対応状況は不明。（出典: https://huggingface.co/sumergoconicio/Clairvoyance-2b）

## 使い方

- 配布元のQuickstartにTransformers、llama.cpp、ONNX Runtime、MLXの利用例がある。Transformers例ではAutoProcessorとAutoModelForImageTextToTextを読み込み、16 kHz mono WAVを入力して英語ASRのsystem指示とprocessor.apply_chat_templateを使いgenerateを呼ぶ。llama.cpp例ではモデルとmmprojを指定し、llama-mtmd-cliの--audioで音声を入力する。

## 変更履歴

- 2026-12-27: 初回登録
