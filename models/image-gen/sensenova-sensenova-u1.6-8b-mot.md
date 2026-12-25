---
name: "SenseNova-U1.6-8B-MoT"
genre: "image-gen"
url: "https://huggingface.co/sensenova/SenseNova-U1.6-8B-MoT"
model: "sensenova/SenseNova-U1.6-8B-MoT"
license: "apache-2.0"
downloads: 4205
likes: 118
created: "2026-11-16"
updated: "2026-11-27"
flags: ["unverified"]
risk_notes: "美的品質の改善や自己修正による文字精度向上はモデル提供者が説明する評価結果で、独立に検証していない。カードには複雑なレイアウト、密な文字、小さな人物ディテール、長文や複数参照画像を使う編集で信頼性が下がる場合があると記載。Seed 244での揺らぎ比較は未確認。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133670029145112695"]
fetched_at: "2026-12-24T23:59:23+00:00"
---

# SenseNova-U1.6-8B-MoT

## 出来ること

- 公式モデルカードによると、同一モデルで画像理解、画像生成、画像編集ができ、テキストと画像を交互に含む出力にも対応する。U1.6の主な用途としてポートレート、ポスター、イラストを挙げ、画像内テキストの自己修正機能も説明している。これらの機能・効果の記載は提供者の説明であり、独立評価ではない。

## 目的・背景

- SenseNova-UシリーズのU1.6モデル。カードでは、U1.5を基に美的表現と創作性を重視し、テキストと画像を交互に生成する自己修正を導入したと説明している。

## 収録ファイル

- 公式カードでは、このリポジトリを元の分割BF16チェックポイントと説明。関連する別リポジトリとして、4/8ステップLoRA、統合BF16・FP8 W8A8・INT8 ConvRot W8A8変換、Q4_0・Q6_K・Q8_0のGGUF変換を案内している。

## 実行条件

- カード記載のQuick startはLinux、CUDA GPU、Python 3.11を使用し、balanced設定の目安はGPUメモリ24 GB、システムRAM 64 GB、モデル用ディスク約35 GB。モデル実装・推論コードはOpenSenseNova/SenseNova-U1リポジトリを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式手順は、SenseNova-U1リポジトリのmainを浅くcloneし、uvでPython 3.11環境を同期、Hugging Face CLIでこのモデルをローカルへ取得し、examples/t2i/inference.pyを実行する流れ。Transformersの例としてAutoModel.from_pretrainedにtrust_remote_code=Trueとdevice_map="auto"を指定する方法も掲載。

## 変更履歴

- 2026-12-25: 初回登録
