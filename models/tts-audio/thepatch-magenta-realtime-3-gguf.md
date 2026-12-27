---
name: "Magenta RealTime 3 GGUF"
genre: "tts-audio"
url: "https://huggingface.co/thepatch/Magenta-RealTime-3-GGUF"
model: "thepatch/Magenta-RealTime-3-GGUF"
license: "cc-by-4.0"
downloads: 1205
likes: 2
created: "2026-12-12"
updated: "2026-12-12"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2131950486018269549"]
fetched_at: "2026-12-27T06:01:37Z"
---

# Magenta RealTime 3 GGUF

## 出来ること

- 入力音声に合わせた伴奏を生成する音声対音声モデル。公式モデルカードでは、入力音声とともにテキストまたは音声のスタイル指定、伴奏の役割指定を受け取り、ステレオ48 kHz音声を出力すると説明されています。配布ページにはQ4_K_M、Q8_0の変換モデルと、どちらにも必要なF32コーデックが掲載されています。

## 目的・背景

- 演奏やDAWの音声に追従するライブ伴奏向けのモデルです。Google DeepMindのモデルカードは、ライブ演奏やインタラクティブな音楽制作を想定用途として挙げています。

## 収録ファイル

- 配布ページ記載: `magenta-realtime-3-base-Q4_K_M.gguf`（1.77 GB）、`magenta-realtime-3-base-Q8_0.gguf`（2.67 GB）、`spectrostream-mrt3-F32.gguf`（247 MB）。テキストでスタイル指定する場合は、Googleの指定リビジョンにあるMusicCoCaリソース（`spm.model`、`text_encoder.tflite`、`mapper.tflite`、`pretrained_vector_quantizer.tflite`）も必要です。

## 実行条件

- 配布ページは `mrt.cpp` での利用を案内し、選んだTransformerとコーデックを同実装のモデルディレクトリに置くよう記載しています。テキストプロンプトを使う場合はMusicCoCaリソースのディレクトリを `MRT_MUSICCOCA` に設定します。公式モデルカードの一般的なリアルタイム実行要件はApple SiliconのPro/Max系です。一方、`mrt.cpp` のREADMEはWindows/LinuxのCUDAまたはVulkan等も案内しており、実行条件は実装とハードウェアに依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの案内に従い、Q4_K_MまたはQ8_0のTransformerとF32コーデックを `mrt.cpp` のモデルディレクトリに配置します。テキストでスタイル指定する場合は、指定されたMusicCoCaリソースも用意して `MRT_MUSICCOCA` を設定します。具体的なビルドや実行手順は `mrt.cpp` のREADMEを参照してください。

## 変更履歴

- 2026-12-27: 初回登録
