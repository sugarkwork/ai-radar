---
name: "Jeveration"
genre: "image-gen"
url: "https://huggingface.co/linlinlinlinsdada/Jeveration"
model: "linlinlinlinsdada/Jeveration"
license: "apache-2.0"
downloads: 1184
likes: 122
created: "2026-11-18"
updated: "2026-11-19"
flags: []
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2123436941647704534"]
fetched_at: "2026-12-25T04:24:18Z"
---

# Jeveration

## 出来ること

- 512×512のテキスト画像生成、エッジ・深度マップからの画像生成、白黒写真の色付け、anime・ghibli・watercolorへのスタイル変換。画像のセグメンテーション、深度、表面法線も同じチェックポイントで推定する。画像変換は学習済みの6タスクに限定される。密な予測はNYUv2の屋内シーンで学習されており、他の内容や画像形状は学習範囲外。

## 目的・背景

- 凍結したQwen3.5-4BにLoRAとタスク別の出力ヘッドを加え、共有乱数状態で画像コードの並列予測を調整する。著者は単一の順伝播による画像生成を提案し、H200 1枚でテキスト画像生成77.8ms、画像変換91.7msと報告している。速度は著者の測定条件に依存する。論文：https://arxiv.org/abs/2611.24738

## 収録ファイル

- jeveration.pt（約4.0GB）：LoRA、決定トークン入力、画像・密な予測ヘッド。decoder512.pt（約1.2GB）：512px用デコーダー。source_decoder512.pt（約1.3GB）：画像変換用の入力条件付きデコーダー。config.json：モデル構成とタスク設定。PyTorchのstate dictionary形式で、Transformers・Diffusersのチェックポイントとして直接は使用できない。

## 実行条件

- 公式READMEはPython 3.12とCUDA GPUを指定。requirements.txtの依存パッケージを導入する。Qwen3.5-4B、TA-TiTok tokenizer、CLIP text towerは初回使用時に別途取得される。Jeverationの重みとコードはApache-2.0。外部モデル・ライブラリはそれぞれのライセンスに従う。

対応言語: 画像生成のプロンプトと画像変換の指示は英語と明記。（出典: https://huggingface.co/linlinlinlinsdada/Jeveration）
日本語対応: 日本語プロンプト・指示の対応可否は不明。公式モデルカードは英語を指定しているが、日本語の明示的な対応・非対応の記述は確認できない。（出典: https://huggingface.co/linlinlinlinsdada/Jeveration）

## 使い方

- 公式コード https://github.com/Carol-lyh/Jeveration を取得し、リポジトリ内で `pip install -r requirements.txt`、`hf download linlinlinlinsdada/Jeveration --local-dir weights` を実行する。テキスト画像生成は `python generate.py --weights weights/jeveration.pt --decoder weights/decoder512.pt --prompt "A stone cottage with a thatched roof" --seed 0 --out samples/`。画像変換は image_to_image.py、密な予測は dense_predict.py、ブラウザデモは app.py を使用する。各スクリプトの --help で引数を確認できる。

## 変更履歴

- 2026-12-25: 初回登録
