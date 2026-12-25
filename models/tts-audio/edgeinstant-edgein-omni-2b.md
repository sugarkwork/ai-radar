---
name: "EdgeIn-Omni-2B"
genre: "tts-audio"
url: "https://huggingface.co/EdgeInstant/EdgeIn-Omni-2B"
model: "EdgeInstant/EdgeIn-Omni-2B"
license: "cc-by-nc-sa-4.0"
downloads: 14747
likes: 31
created: "2026-12-15"
updated: "2026-12-16"
flags: []
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/crazyMLguy/status/2133371514720493729"]
fetched_at: "2026-12-25T08:13:10Z"
---

# EdgeIn-Omni-2B

## 出来ること

- テキスト・音声・画像・動画を入力し、テキストや音声を出力するモデル。公式READMEでは、発話中も入力を処理する全二重会話と音声セッション中のツール呼び出しを説明している。

## 目的・背景

- 端末内で知覚・推論・音声生成を行う用途向け。Encoder-Thinker-Talker構成を採用し、Qwen3.5-2Bを基にしている。名称は2Bだが、作者のREADMEでは音声生成部分を含めて総計3.0Bパラメータと説明している。

## 収録ファイル

- 公式モデルカードはSafetensors形式とF32・BF16を表示。公式READMEでは標準版のサイズを6.9 GBとし、別のINT8版と区別している。GitHub側には実行コード、examples、docs、testsがある。コードはApache 2.0、重みはCC BY-NC-SA 4.0。

## 実行条件

- 公式の音声会話手順はPython 3.10～3.14、NVIDIA GPU、C++コンパイラ、CUDA Toolkitを要求する。pyproject.tomlにはtorch>=2.6、transformers==5.12.1、torchvision、accelerate、Pillow、safetensors、numpy、scipy、soundfile、av、regexを記載。vLLM用追加依存はvllm==0.24.0。各種エッジ機器の実行環境はチップ別の最適化実装で、公開参照ランタイムはNVIDIA GPU向け。

対応言語: モデルカードの言語指定は中国語・英語。作者の評価文書には両言語の音声認識と英中・中英音声翻訳の結果がある。その他の機能別対応範囲は不明。（出典: https://raw.githubusercontent.com/EdgeInstant/EdgeIn-Omni-2B/main/docs/release/evaluation.md）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順はGitHubリポジトリをcloneし、そのルートで `pip install ".[server]"` を実行。Hugging Face CLIを用意して `hf download EdgeInstant/EdgeIn-Omni-2B --local-dir EdgeIn-Omni-2B`、続いて `edgeinstant-server --bundle ./EdgeIn-Omni-2B` を実行する。ブラウザで127.0.0.1:18611を開きマイクを有効化する。作者は音声の回り込み防止にヘッドホンを推奨。画像入力にはTransformersのAutoProcessorとAutoModelを使う例もある。

## 変更履歴

- 2026-12-25: 初回登録
