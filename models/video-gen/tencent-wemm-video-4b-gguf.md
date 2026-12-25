---
name: "WeMM-Video-4B · GGUF Q4_K_M"
genre: "video-gen"
url: "https://huggingface.co/tencent/WeMM-Video-4B-GGUF"
model: "tencent/WeMM-Video-4B-GGUF"
license: "apache-2.0"
downloads: 18939
likes: 8
created: "2026-11-17"
updated: "2026-12-08"
flags: []
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/neuronxwhite/status/2123717945352171589"]
fetched_at: "2026-12-25T17:47:57Z"
---

# WeMM-Video-4B · GGUF Q4_K_M

## 出来ること

- テキスト、画像、音声、動画を入力し、テキストで応答するGGUF Q4_K_M版。動画は映像フレームのみ、または元の音声トラックと合わせて処理する例が掲載されています。モデルカードでは中国語・英語の二言語モデルファミリーと説明されています。

## 目的・背景

- WeMM native runtimeで実行するWeMM-Video-4Bの量子化バンドルです。選択されたattentionおよび入出力テンソルはBF16で保持するQ4_K_Mレシピと説明されています。

## 収録ファイル

- language.gguf（4.90 GiB）、mmproj.gguf（0.63 GiB）、audio.gguf（2.00 GiB）。3つのGGUFファイルは同じHugging Face revisionで揃えるよう案内されています。

## 実行条件

- WeMM native runtimeをビルドし、huggingface_hubをインストールして利用します。公式READMEはCPUランタイムでテキスト・画像・音声・音声付き動画の生成チェックを行ったと報告しています。これは配布者による検証記述で、独立した実機検証ではありません。

対応言語: モデルファミリーは中国語・英語の二言語として説明されている。入力・出力言語の対応範囲はこの記述以上には特定されていない。（出典: https://huggingface.co/tencent/WeMM-Video-4B-GGUF/blob/main/README.md）
日本語対応: 日本語の入力・出力対応はモデルカードで明示されていないため不明。（出典: https://huggingface.co/tencent/WeMM-Video-4B-GGUF/blob/main/README.md）

## 使い方

- WeMM-Videoリポジトリのルートで、例にある `python native/run_hf.py --repo-id tencent/WeMM-Video-4B-GGUF` に入力オプションを加えて実行します。画像は `--image`、音声は `--audio`、動画のみは `--video`、映像と元音声は `--video-audio` を指定し、`--prompt` と `--output` も渡します。例では動画のフレーム数を `--max-frames 16` に設定しています。詳しい依存関係やビルド手順は公式のnative guideを参照してください。

## 変更履歴

- 2026-12-25: 初回登録
