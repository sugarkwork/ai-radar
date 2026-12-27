---
name: "Ming-3.0-tts-0.5B"
genre: "tts-audio"
url: "https://huggingface.co/inclusionAI/Ming-3.0-tts-0.5B"
model: "inclusionAI/Ming-3.0-tts-0.5B"
license: "mit"
flags: ["unverified"]
risk_notes: "モデルカードの実行テスト環境はNVIDIA H800-80GBおよびH20-96G、CUDA 12.4。投稿者のRTX 3090での動作報告は公式の実行条件として確認できず、必要VRAMなどの条件も資料に明記されていない。"
downloads: 21464
likes: 273
created: "2026-09-22"
updated: "2026-11-19"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GillelandKristi/status/2136944494159315358"]
fetched_at: "2026-12-26T23:59:36Z"
---

# Ming-3.0-tts-0.5B

## 出来ること

- 公式モデルカードは、中国語・英語・ドイツ語・スペイン語・フランス語・韓国語・日本語の音声合成、短い参照音声を使うゼロショット音声クローニング、自然言語による声の設計、話し方の指示、感情・速度・高さ・音量の制御を記載。14種のインラインタグによる発声表現の制御も説明している。機能と評価値は配布者の説明・評価であり、ここでは独立に再測定していない。

## 目的・背景

- Qwen2.5-0.5Bを基盤とする密な0.5Bパラメータの音声合成チェックポイント。モデルカードによれば、バックボーン、DiTヘッド、音声トークナイザー、話者エンコーダー、テキストトークナイザーを含む。

## 収録ファイル

- モデルカードのFiles一覧では、約2.96 GBのmodel.safetensors、campplus.onnx、設定・トークナイザー関連ファイル、README、LICENSEなどを掲載。

## 実行条件

- このHugging Faceリポジトリはチェックポイント配布用で、単独の推論環境は含まない。推論には作者のMing-3.0-tts GitHubリポジトリが必要で、READMEの手順は依存関係の導入、チェックポイントの取得、CLIまたはPython APIからの実行。公式モデルカードに記載されたテスト環境はNVIDIA H800-80GBまたはH20-96G、CUDA 12.4。flash-attnは任意で、未導入時はPyTorch SDPAにフォールバックする。

対応言語: 公式モデルカードが記載する音声合成言語は中国語、英語、ドイツ語、スペイン語、フランス語、韓国語、日本語。四川語・広東語は方言制御として別記。（出典: https://huggingface.co/inclusionAI/Ming-3.0-tts-0.5B）
日本語対応: 日本語の音声合成を公式モデルカードに記載。MULTILINGUALタスクではJapanese用のlanguage_id指定が必要。（出典: https://huggingface.co/inclusionAI/Ming-3.0-tts-0.5B）

## 使い方

- 公式モデルカードの例では、Ming-3.0-ttsリポジトリを取得してrequirements.txtを導入し、Hugging Face Hub CLIでチェックポイントを取得後、infer.pyにtask、language_id、text、必要に応じて参照音声とそのテキストを渡す。Python APIはming_tts.MingTTSを使用する。日本語など一部言語をMULTILINGUALタスクで使う場合はlanguage_idが必要。

## 変更履歴

- 2026-12-27: 初回登録
