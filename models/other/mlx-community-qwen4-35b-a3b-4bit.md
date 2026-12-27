---
name: "Qwen4-35B-A3B-4bit（MLX Community 4-bit量子化）"
genre: "other"
url: "https://huggingface.co/mlx-community/Qwen4-35B-A3B-4bit"
model: "mlx-community/Qwen4-35B-A3B-4bit"
license: "apache-2.0"
downloads: 67804
likes: 60
created: "2026-12-04"
updated: "2026-12-04"
flags: ["unverified"]
risk_notes: "投稿者は64GBメモリのMac向けとして紹介しているが、この配布物のモデルカードでは画像入力の短時間テストでピークメモリ約33GB（M3 Ultra）と記載されている。環境や入力による必要量・実用性能は未確認。動画入力には非対応。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ZhongRichard/status/2132015414552993867"]
fetched_at: "2026-12-27T05:33:13.897555+00:00"
---

# Qwen4-35B-A3B-4bit（MLX Community 4-bit量子化）

## 出来ること

- MLX形式のQwen4-35B-A3B 4-bit量子化モデル。モデルカードによるとテキストと画像を入力でき、動画入力には対応しない。元のモデルカードはQwen4を因果言語モデル＋ビジョンエンコーダと説明している。投稿者は多モーダルモデルとして紹介している。

## 目的・背景

- 投稿者は、家庭用・制作向けのローカルAIモデル一覧の一つとして本モデルを挙げ、64GBメモリのMacまたは24～32GB VRAMのPCを目安として記載している。これは投稿者による構成目安であり、配布元の保証ではない。モデル配布者は、元モデルをMLX形式へ変換し、4-bit量子化したと説明している。

## 収録ファイル

- Hugging FaceのモデルリポジトリにMLX形式のモデルファイルを配布。モデルカードには、bf16重みをgroup size 64の4-bit affine方式で量子化（1重みあたり4.6 bit）し、routerとvision encoderはbf16のままと記載。

## 実行条件

- モデルカードの手順はApple MLX環境向け。`mlx-vlm`またはMLX LMを使う例があり、モデルカード記載の画像入力テストではM3 Ultra上でピークメモリ約33GB。これは特定の短時間テストの値で、他環境の必要メモリや実用性能を示すものではない。

対応言語: 言語モデルとしての自然言語対応範囲は、確認した一次資料では明示されていない。（出典: https://huggingface.co/Qwen/Qwen4-35B-A3B）
日本語対応: 日本語の入力・出力対応は確認した一次資料に明記がなく不明。（出典: https://huggingface.co/Qwen/Qwen4-35B-A3B）

## 使い方

- モデルカードのMLX LM例では、指定ブランチのmlx-lmをインストールし、`mlx_lm.generate --model mlx-community/Qwen4-35B-A3B-4bit --prompt "hello"` を実行する。画像入力では `--image photo.jpg` と、プロンプト内の `<|vision_start|><|image_pad|><|vision_end|>` を使う例が掲載されている。Hugging Faceの利用案内には `mlx-vlm` のPython例もある。

## 変更履歴

- 2026-12-27: 初回登録
