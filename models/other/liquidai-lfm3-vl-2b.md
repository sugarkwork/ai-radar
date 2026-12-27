---
name: "LiquidAI/LFM3-VL-2B"
genre: "other"
url: "https://huggingface.co/LiquidAI/LFM3-VL-2B"
model: "LiquidAI/LFM3-VL-2B"
license: "other"
downloads: 60262
likes: 325
created: "2026-10-19"
updated: "2026-12-18"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2131318030990991568"]
fetched_at: "2026-12-27T19:23:25+00:00"
---

# LiquidAI/LFM3-VL-2B

## 出来ること

- Liquid AIのモデルカードでは、テキスト・画像・動画を入力する1.92Bパラメータの視覚言語モデルと説明されています。動画は既定で毎秒2フレーム、4〜768フレームとして処理。文書・チャート・アプリ画面の読解、画像内の物体発見、空間推論などを用途に挙げています。モデルカードはコーディング、複数ターンの会話、複雑な推論には推奨していません。

## 目的・背景

- オンデバイスでの視覚理解を目的とする、Liquid AIのLFM3系モデルです。以下の用途・性能に関する記述は配布者の説明であり、独立した評価結果ではありません。

## 収録ファイル

- 公式配布ページにはBF16のSafetensorsモデルがあり、モデルカードはGGUF、MLX、ONNX、OpenVINO形式も利用先として案内しています。GGUF等は各形式の配布先・実行環境を確認してください。

## 実行条件

- 公式モデルカードのTransformers例は transformers>=5.21.0、torch、torchvision、Pillowを使用し、trust_remote_code=Trueを指定します。BF16例はGPU推論向けと記載。ローカル推論にはllama.cpp b11960以降とGGUFを推奨し、動画入力にはffmpegがPATH上に必要です。実行環境やハードウェアによる要件は利用する形式・推論フレームワークに依存します。

対応言語: モデルカード記載の対応言語は英語、アラビア語、中国語、フランス語、ドイツ語、イタリア語、日本語、韓国語、ポルトガル語、スペイン語、ベトナム語、タイ語、インドネシア語、ヒンディー語、ロシア語、ポーランド語。（出典: https://huggingface.co/LiquidAI/LFM3-VL-2B）
日本語対応: モデルカードの対応言語一覧に日本語を含む。（出典: https://huggingface.co/LiquidAI/LFM3-VL-2B）

## 使い方

- モデルカードにTransformersの画像入力例と、llama.cppでのローカル実行例があります。llama.cppでは `llama serve -hf LiquidAI/LFM3-VL-2B-GGUF:Q4_0` などで起動し、画像は `--image <IMAGE PATH>`、動画は `--video <VIDEO PATH>` を指定する手順です。動画のフレーム数やFPSはフレームワーク別に設定方法が異なります。

## 変更履歴

- 2026-12-27: 初回登録
