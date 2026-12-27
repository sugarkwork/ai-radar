---
name: "Robin"
genre: "tts-audio"
url: "https://huggingface.co/FixedSeed/Robin"
model: "FixedSeed/Robin"
license: "other"
downloads: 377
likes: 30
created: "2026-11-09"
updated: "2026-11-16"
flags: ["unverified"]
risk_notes: "GPUメモリ値、音声変換時に言葉・タイミング・話し方を保つという説明、LoRA学習の品質は配布者の記載であり、独立した実機検証は未確認。ライセンスはFixed Seed Open License。GitHubリポジトリには別途Apache-2.0ライセンスファイルもあるため、コードとモデル重みの利用条件を区別して確認すること。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/wildmindai/status/2125025605993541864"]
fetched_at: "2026-12-27T19:54:37Z"
---

# Robin

## 出来ること

- テキストから音声を生成し、文章で声の特徴を指定できる。最大45秒の録音を別の声で再生成する音声変換と、文字起こし付き録音から声のLoRAを学習する機能も案内されている。英語・日本語を個別または同じ文中で指定でき、出力は48 kHzと記載。これらは配布者の説明で、品質や保持効果を独立検証した結果ではない。

## 目的・背景

- 配布者は、音声制作向けに設計したオープンウェイトモデルとして公開し、声のデザイン、録音の声変換、専用LoRAの学習を用途に挙げている。

## 収録ファイル

- モデル重み（robin_v1.safetensors、robin_vae.safetensors）、設定・トークナイザーファイル、CosyVoice 3音声トークナイザー、Robinの声LoRA、Pythonパッケージ、ComfyUIノードとワークフロー例を配布ページで確認。

## 実行条件

- 配布者の記載ではbf16時のピークGPUメモリ目安は、音声生成8.2 GB、音声変換9.1 GB、LoRA学習9.9 GB。必要なソフトウェア依存関係や導入手順は公式READMEを参照。

対応言語: 英語、日本語。`--lang en`、`--lang ja`、または両言語を一文中で使う `--lang mix` が記載されている。（出典: https://huggingface.co/FixedSeed/Robin/blob/main/README.md）
日本語対応: 日本語の音声生成に対応するとREADMEに記載。`--lang ja` で指定可能。（出典: https://huggingface.co/FixedSeed/Robin/blob/main/README.md）

## 使い方

- 公式READMEの例では、Hugging Face CLIで配布物を取得し、`pip install ./package` で導入後、`python -m robin speak` に文章・声の説明・出力先を指定して生成する。音声変換は `--convert` に入力録音を指定する。LoRA学習は同名の音声クリップと `.txt` 文字起こしを用意して `python -m robin prep`、続けて `python -m robin train` を実行する。ComfyUIでは `comfyui-robin` を `custom_nodes` に置き、付属requirementsをインストールする手順がある。

## 変更履歴

- 2026-12-27: 初回登録
