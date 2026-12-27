---
name: "WearAct-480p"
genre: "video-gen"
url: "https://huggingface.co/TaobaoTmall-AlgorithmProducts/WearAct-480p"
model: "TaobaoTmall-AlgorithmProducts/WearAct-480p"
license: "cc-by-nc-nd-4.0"
downloads: 1071
likes: 36
created: "2026-12-08"
updated: "2026-12-09"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/bdsqlsz/status/2132133690193084748"]
fetched_at: "2026-12-27T02:31:19.595386+00:00"
---

# WearAct-480p

## 出来ること

- 入力動画と服の参照画像を使い、動画の各チャンクを順次処理するバーチャル試着を行うモデル。公式モデルカードは、将来フレームを参照しない因果ストリーミングと、服に関する一部の動作への応答を説明している。品質・安定性・速度の数値は配布者の報告であり、独立検証済みの結果ではない。

## 目的・背景

- WearActの480p因果ストリーミング用チェックポイント。Wan2.2-5Bを基盤にした約50億パラメータのbfloat16 safetensors重みとして公開されている。

## 収録ファイル

- モデル配布ページにはREADME、config.json、model.safetensors（約9.31 GiB）が掲載されている。基盤モデルWan-AI/Wan2.2-TI2V-5Bのconfig.json、Wan2.2_VAE.pth、umt5-xxlテキストエンコーダー／トークナイザーも必要と説明されている。

## 実行条件

- 公式READMEはPython 3.11環境、PyTorch 2.6以降を推奨し、CUDA版PyTorchとrequirements.txtの依存関係を案内している。flash-attnは任意で、未導入時はPyTorch SDPAへフォールバックすると記載。GPU構成や実行時のVRAM要件はこのモデルカードの記載だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式手順では、WearActリポジトリを取得して依存関係を入れ、Wan2.2基盤モジュールとWearAct-480p重みを取得する。単一動画はinference/main.pyにモデルパス、チェックポイント、入力動画、参照画像、プロンプト、出力先を指定して実行できる。Python APIではWanVideoEditPipelineを読み込み、pipe.stream(prompt, video, reference_image, seed)からチャンクを順次受け取る。実際の環境での動作は確認していない。

## 変更履歴

- 2026-12-27: 初回登録
