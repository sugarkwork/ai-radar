---
name: "SenseNova-Realita V1.0"
genre: "video-gen"
url: "https://huggingface.co/sensenova/SenseNova-Realita-V1.0"
model: "sensenova/SenseNova-Realita-V1.0"
license: "モデル重みとMiniMax-H3由来コンポーネントの利用・再配布にはMiniMax H3 Community License Agreementが適用される。推論コードはApache License 2.0。"
downloads: 1077
likes: 300
created: "2026-12-02"
updated: "2026-12-12"
flags: ["unverified"]
risk_notes: "投稿記載のComfyUI設定（Euler、LCM、Video Shift 5.0 / 12.0、Audio Shift 3.0、および音声出力層・正規化層の設定）は、確認した対象モデルの公式資料では裏付けを確認できず、投稿者の推奨として扱う。日本語の対応可否も一次資料で確認できない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2132458661372928252"]
fetched_at: "2026-12-26T17:05:35Z"
---

# SenseNova-Realita V1.0

## 出来ること

- モデルカードは、参照画像をもとに、テキストから音声と動画を生成するモード、入力音声に合わせて動画を生成するモード、参照音声の声質を条件にテキストから音声と動画を生成するモードを説明している。チャンクごとに4回のdenoising stepsを使うとも記載。

## 目的・背景

- インタラクティブなデジタルヒューマン向けのリアルタイム音声・動画生成モデルとして公開。モデルカードはMiniMax-H3を基盤とし、動画をチャンク単位で生成すると説明している。

## 収録ファイル

- モデルカードはRealita専用のtransformer_realita/と、実行時に共有されるMiniMax-H3コンポーネントを含むと説明している。対象リポジトリのファイル一覧ではaudio_scheduler、audio_vae、processor、scheduler、text_encoder、tokenizer、transformer_realita、vaeなどを確認できる。

## 実行条件

- 公式README記載のネイティブ実行環境はLinux、Python 3.11.13、CUDA 12.6、PyTorch 2.13.0、FlashAttention-3。既定構成は同一ノードのNVIDIA Hopper GPU 4基。公式READMEは別経路としてLightX2VのFP8プリセットによる単一RTX 5090での実行も案内している。重みの利用・再配布にはMiniMax H3 Community License Agreementが適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順は、推論コードリポジトリを用意し、`hf download sensenova/SenseNova-Realita-V1.0 --local-dir ./checkpoints/SenseNova-Realita-V1.0`でチェックポイントを配置してから、リポジトリのルートで`torchrun --standalone --nproc_per_node=4 -m sensenova_realita.infer --config configs/inference.yaml`を実行するもの。Hugging Faceで認証を求められた場合は、アクセス権のあるアカウントでログインするよう案内されている。投稿のComfyUI設定値は公式資料で確認できた設定としては扱わない。

## 変更履歴

- 2026-12-26: 初回登録
