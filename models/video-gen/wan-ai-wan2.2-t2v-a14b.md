---
name: "Wan2.2-T2V-A14B"
genre: "video-gen"
url: "https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B"
model: "Wan-AI/Wan2.2-T2V-A14B"
license: "apache-2.0"
downloads: 7949
likes: 682
created: "2025-07-24"
updated: "2025-08-07"
flags: ["unverified"]
risk_notes: "投稿記載のComfyUI再配布物、FP8各14.3GB、48GB GPUでの実行は対象の公式モデルカード／READMEでは確認できない。公式READMEの標準単一GPU例は少なくとも80GB VRAMと記載している。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/wquguru/status/2122910450111443289"]
fetched_at: "2026-12-23T15:19:03Z"
---

# Wan2.2-T2V-A14B

## 出来ること

- 公式モデルカードによると、Wan2.2-T2V-A14Bは480Pおよび720Pの5秒動画を生成するテキスト動画モデル。これは配布者の説明であり、ここで独立に品質や速度を測定したものではない。

## 目的・背景

- 公式モデルカードはMoE構成について、高ノイズ段階用と低ノイズ段階用の専門家を使い、各専門家は約14B、合計27Bで各ステップに有効なパラメータは14Bと説明している。

## 収録ファイル

- 対象はWan-AIの公式Hugging Faceリポジトリ。APIのファイル一覧にはhigh_noise_modelとlow_noise_modelの重み、VAE、テキストエンコーダー関連ファイルなどがある。投稿で言及されたComfyUI再配布物の内容・サイズは、この対象リポジトリの仕様として扱わない。

## 実行条件

- 公式READMEはPyTorch 2.4.0以上とrequirements.txtの導入を案内している。単一GPUのT2V-A14B推論例には少なくとも80GB VRAMと記載があり、OOM時の低減策として--offload_model True、--convert_model_dtype、--t5_cpuを挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順は、Wan2.2リポジトリを取得して依存関係を導入し、huggingface-cli download Wan-AI/Wan2.2-T2V-A14B --local-dir ./Wan2.2-T2V-A14B で重みを取得する。推論例: python generate.py --task t2v-A14B --size 1280*720 --ckpt_dir ./Wan2.2-T2V-A14B --offload_model True --convert_model_dtype --prompt "Two anthropomorphic cats in comfy boxing gear and bright gloves fight intensely on a spotlighted stage."

## 変更履歴

- 2026-12-23: 初回登録
