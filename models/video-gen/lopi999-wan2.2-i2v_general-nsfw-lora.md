---
name: "Wan2.2 I2V General NSFW LoRA"
genre: "video-gen"
url: "https://huggingface.co/lopi999/Wan2.2-I2V_General-NSFW-LoRA"
model: "lopi999/Wan2.2-I2V_General-NSFW-LoRA"
license: "mit"
downloads: 539137
likes: 280
created: "2025-09-17"
updated: "2026-12-13"
flags: ["unverified"]
risk_notes: "投稿者はHigh/Low用LoRAを分けてComfyUIで使い、Lightx2vの4ステップ加速LoRAと直列に読み込む手順を述べているが、公式モデルカードではこの組み合わせや設定を確認できない。配布者のREADMEはDiffusersのサンプルを掲載し、モデルページ上のタスク表示はText-to-Image。I2V専用という投稿者の説明との関係はカード上で明確でない。いずれの手順も実用・再現性は未確認。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/hiwise_aigc/status/2132062534211645900"]
fetched_at: "2026-12-15T06:55:50.417843+00:00"
---

# Wan2.2 I2V General NSFW LoRA

## 出来ること

- 配布者のモデルカードは、Wan-AI/Wan2.2-I2V-A14Bをベースモデルとして挙げ、トリガーワード「nsfwsks」を案内している。投稿者は、NSFW向けの動画生成に使えると説明している。効果は独立に確認していない。

## 目的・背景

- 投稿者は、614MBのファイルでWan 2.2のNSFW動画生成を可能にすると紹介し、月間50万・累計120万ダウンロードと述べている。モデルページの表示では各LoRAファイルが614MB。ダウンロード数は計測時点のHugging Face API値を別途記録。

## 収録ファイル

- Hugging Faceの公式ファイル一覧にはNSFW-22-H-e8.safetensorsとNSFW-22-L-e8.safetensorsがあり、各614MBと表示される。READMEはHugging FaceがCivitaiのモデル1307155のミラーであると記載。

## 実行条件

- 配布者の使用例はDiffusers、Transformers、Accelerateをインストールし、Wan-AI/Wan2.2-I2V-A14Bを読み込んでからこのLoRAをロードする内容。例ではbfloat16とcudaを指定し、Apple端末ではmpsへの切り替えコメントがある。必要なハードウェアやメモリ条件はカードに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 投稿者のComfyUI手順: High分岐にNSFW-22-H-e8、Low分岐にNSFW-22-L-e8を割り当てる。Lightx2v 4-step加速LoRAは置き換えず、直列に読み込む。投稿者は対象をWan2.2-I2V-A14Bと説明している。これらのComfyUI設定は配布者のREADMEでは確認できず、再現性は未確認。READMEの別例ではDiffusersでベースモデルを読み込み、`pipe.load_lora_weights("lopi999/Wan2.2-I2V_General-NSFW-LoRA")`を呼び出し、プロンプトにトリガーワードを使う。

## 変更履歴

- 2026-12-15: 初回登録
