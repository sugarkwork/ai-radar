---
name: "NVIDIA NemotronLabs AI for Media Sports Basketball"
genre: "other"
url: "https://huggingface.co/nvidia/NVIDIA-NemotronLabs-AI-for-Media-Sports-Basketball"
model: "nvidia/NVIDIA-NemotronLabs-AI-for-Media-Sports-Basketball"
license: "other"
downloads: 2665
likes: 14
created: "2026-09-17"
updated: "2026-11-03"
flags: ["unverified"]
risk_notes: "カードはBF16の最低構成をA100 80GBまたはH100 80GBとする一方、対応ハードウェア欄にはL40Sも挙げています。L40Sでの必要メモリや実行条件は明記されていないため不明です。"
type: "model"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/tokufxug/status/2122147621410398501"]
fetched_at: "2026-12-20T09:23:21Z"
---

# NVIDIA NemotronLabs AI for Media Sports Basketball

## 出来ること

- 公式モデルカードは、バスケットボールのプレー映像を対象に、選手の動作、シュートの種類と結果、リバウンド、プレー構造、背番号やチームカラーの識別について、選択式・自由記述の質問応答と構造化キャプション生成を行うモデルと説明しています。入力は動画・音声・画像・テキスト、出力はテキストです。これらはカードに記載された機能であり、独立した性能実測を示すものではありません。

## 目的・背景

- 公式モデルカードによると、Nemotron 3 Nano Omniを基に、公開BARDデータセット由来のバスケットボール映像と質問応答データで追加学習されています。カードには、51試合の11,218プレークリップと127,211件の質問応答例が記載されています。

## 収録ファイル

- 公式モデルリポジトリのカードには、動画推論用のvideo_inference.pyとフレームサンプリング用のvideo_io.pyが記載されています。コードや重みの取得・実行は行っていません。

## 実行条件

- 公式READMEはLinux、Python 3.12、NVIDIA Driver 570以降を案内し、BF16の最低GPU構成をA100 80GBまたはH100 80GBの単一GPUとしています。依存関係はリポジトリのrequirements.txtを参照し、Linux aarch64ではrequirements-linux-aarch64.txtを使用します。GB10/DGX Sparkではtriton==3.9.0が追加で必要とされ、aarch64ではdecord2を使います。初回ロード時にnvidia/C-RADIOv4-Hの視覚コードも取得すると記載されています。利用条件はOpenMDW License Agreement v1.1です。

対応言語: 公式モデルカードは入力言語の対応を英語のみと記載。（出典: https://huggingface.co/nvidia/NVIDIA-NemotronLabs-AI-for-Media-Sports-Basketball）
日本語対応: 公式モデルカードが対応言語を英語のみと明記しているため、日本語は公式記載の対応範囲外。（出典: https://huggingface.co/nvidia/NVIDIA-NemotronLabs-AI-for-Media-Sports-Basketball）

## 使い方

- 公式READMEのCLI例は、環境をセットアップした後、モデルリポジトリ内で `python video_inference.py --video basketball_play.mp4 --question "Analyze the basketball video and extract all player actions..."` を実行する手順です。カードはプレー全体を含むMP4を推奨し、既定のサンプリングを毎秒2フレーム・最大32フレーム、生成上限を512トークンと説明しています。音声を使わない場合は `--no-audio`、音声抽出を強制する場合は `--extract-audio-wav` を指定できます。手順は公式資料に掲載されていますが、実行確認済みではありません。

## 変更履歴

- 2026-12-20: 初回登録
