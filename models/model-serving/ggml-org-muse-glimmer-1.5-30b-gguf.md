---
name: "Muse Glimmer 1.5 30B GGUF"
genre: "model-serving"
url: "https://huggingface.co/ggml-org/Muse-Glimmer-1.5-30B-GGUF"
model: "ggml-org/Muse-Glimmer-1.5-30B-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "実機での動作、必要メモリ、性能は未確認。自然言語の対応範囲と日本語対応は、このモデルカードでは確認できない。"
downloads: 203115
likes: 15
created: "2026-12-18"
updated: "2026-12-18"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/aiaicreate/status/2134932790110224549"]
fetched_at: "2026-12-22T07:56:57.307505+00:00"
---

# Muse Glimmer 1.5 30B GGUF

## 出来ること

- モデルカードは、テキスト入力に加えて画像・動画入力に対応し、テキストを出力するモデルとして説明している。llama.cppで画像・動画を扱うには同ページ記載の対応版が必要。

## 目的・背景

- GGUF形式で配布されるMuse Glimmer 1.5 30Bの量子化モデル。モデルカードにはQ4_K_M、Q8_0、BF16の各版と、画像・動画用projector、任意利用のDFlash-2 assistantが記載されている。

## 収録ファイル

- ページ上の一覧では、主モデルはQ4_K_M（19.2 GB）、Q8_0（29.6 GB）、BF16（55.7 GB）。DFlash-2 assistantはQ4_0（1.57 GB）、Q8_0（2.96 GB）、BF16（5.56 GB）。画像・動画用projectorも別コンポーネントとして示されている。

## 実行条件

- モデルカードは、画像・動画対応にllama.cpp #35153以降を指定している。ファイルサイズは量子化ごとに異なるが、実際に必要なRAM/VRAMや対応ハードウェアの条件はページ上で確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載のllama.cpp手順: macOS/Linuxでは `curl -LsSf https://llama.app/install.sh | sh`、Windowsでは `winget install llama.cpp`。続いて `llama serve -hf ggml-org/Muse-Glimmer-1.5-30B-GGUF:Q4_K_M` でサーバーを起動、または `llama cli -hf ggml-org/Muse-Glimmer-1.5-30B-GGUF:Q4_K_M` でターミナルから実行する。画像・動画対応にはllama.cpp #35153以降を使い、DFlash-2 assistantを利用する場合は `--spec-type draft-dflash2` を追加する。

## 変更履歴

- 2026-12-22: 初回登録
