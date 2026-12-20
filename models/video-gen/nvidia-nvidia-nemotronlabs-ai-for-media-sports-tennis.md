---
name: "NVIDIA NemotronLabs AI for Media Sports Tennis"
genre: "video-gen"
url: "https://huggingface.co/nvidia/NVIDIA-NemotronLabs-AI-for-Media-Sports-Tennis"
model: "nvidia/NVIDIA-NemotronLabs-AI-for-Media-Sports-Tennis"
license: "other"
flags: ["unverified"]
risk_notes: "unverified：記載された手順による実行、実用性、再現性は未確認。モデルカードは言語対応を英語のみとしている。"
downloads: 2089
likes: 27
created: "2026-09-01"
updated: "2026-10-30"
type: "model"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/tokufxug/status/2122147621410398501"]
fetched_at: "2026-12-20T09:22:57+00:00"
---

# NVIDIA NemotronLabs AI for Media Sports Tennis

## 出来ること

- NVIDIAは、テニスのポイント映像を中心としたマルチモーダル入力に対し、ショットやコート上の位置、選手の動き、試合情報、ルール、音声の手掛かりについて、選択式または自由回答の質問応答を行うモデルと説明している。動画はMP4で最長2分、音声はWAV/MP3、画像はJPEG/PNG、テキストにも対応すると記載。モデルカードの言語対応記載は英語のみ。これらは配布者の説明であり、回答品質を独立に測定した結果ではない。

## 目的・背景

- Nemotron 3 Nano Omniを基に、NVIDIA社内の手動ラベル付きテニス映像データで追加学習したモデル。モデルカードは学習データを43,000ポイント映像・239試合にわたる131万件の質問応答ペアと説明している。

## 収録ファイル

- モデルリポジトリには推論用のvideo_inference.py、video_io.py、サンプルのポイント映像 media/full_tennis_point.mp4 が含まれるとモデルカードに記載。実ファイルの内容や動作はこの確認では検証していない。

## 実行条件

- モデルカードの推奨条件はLinux、Python 3.12、NVIDIAドライバー570以上。BF16で単一GPUの場合はA100 80GBまたはH100 80GBを最低条件として挙げている。pip手順ではrequirements.txt（Linux aarch64はrequirements-linux-aarch64.txt）を使い、GPUとCUDAカーネルを確認してから推論する。Docker手順はNeMo AutoModel 26.06コンテナとNVIDIA Container Toolkitを要求。GB10/DGX Sparkでは追加でtriton==3.9.0の導入、Linux aarch64ではdecord2を使う旨も記載。OpenMDW-1.1の利用条件が適用される。

対応言語: モデルカードが明記する言語対応は英語のみ。（出典: https://huggingface.co/nvidia/NVIDIA-NemotronLabs-AI-for-Media-Sports-Tennis）
日本語対応: 日本語対応はモデルカードに記載されておらず、同カードの明示的な言語対応は英語のみ。（出典: https://huggingface.co/nvidia/NVIDIA-NemotronLabs-AI-for-Media-Sports-Tennis）

## 使い方

- モデルカードのCLI手順：リポジトリにあるvideo_inference.pyのディレクトリで、記載されたpipまたはDockerの環境を準備し、python video_inference.py を実行する。既定では同梱サンプル映像と既定質問を使い、独自映像・質問は --video /path/to/point.mp4 と --question '質問' で指定する。音声を使う場合は入力映像に音声トラックを含める。モデルカード記載の既定推論設定は毎秒2フレーム、最大128フレーム、新規256トークン、greedy decode。手順の実行確認はしていない。

## 変更履歴

- 2026-12-20: 初回登録
