---
name: "Gemma 4 E2B"
genre: "model-serving"
url: "https://huggingface.co/google/gemma-4-E2B"
model: "google/gemma-4-E2B"
license: "apache-2.0"
downloads: 75048
likes: 591
created: "2026-03-02"
updated: "2026-11-03"
flags: ["unverified"]
risk_notes: "公式資料のE2Bメモリ目安はBF16 11.4GB、SFP8 5.7GB、Q4_0 2.9GBで、推論ツールや環境により変動する。投稿の8GB RAMでの実用性、Magnitude・Hermes Agentとの組み合わせ、および完全オフライン動作は公式資料で確認できない。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RealMarvelX/status/2133207750867886432"]
fetched_at: "2026-12-25T23:29:30Z"
---

# Gemma 4 E2B

## 出来ること

- Google DeepMindのモデルカードは、E2Bについてテキスト・画像・音声の入力、テキスト生成、画像理解、音声処理、動画のフレーム列による理解、コーディング、推論、function callingをモデルファミリーの能力として説明している。小型モデルはノートPCやモバイル端末でのローカル実行を想定して設計されたと説明されている。特定の端末での性能や投稿にあるエージェント連携は確認されていない。

## 目的・背景

- Google DeepMindが公開するGemma 4ファミリーのオープンウェイトモデル。E2Bは2.3B effective parameters（埋め込み込み5.1B）、コンテキスト長128K。モデルカードにはTransformersでの読み込み・生成例がある。

## 収録ファイル

- Hugging Face上の公式モデルリポジトリにモデルカードとモデル関連ファイルが公開されている。公式APIのライセンス表示はApache 2.0。

## 実行条件

- 公式モデルカードのTransformers例は transformers と accelerate をインストールし、AutoProcessor と AutoModelForMultimodalLM で読み込む。音声・動画処理例では追加依存関係を使う場合がある。Google公式資料の推論メモリ目安はE2BでBF16 11.4GB、SFP8 5.7GB、Q4_0 2.9GB。数値は推論ツールや環境で変動する。

対応言語: 公式モデルカードはGemma 4ファミリーについて140超の言語で事前学習し、35超の言語をすぐ使える言語サポートとして説明する。E2B個別の対応言語一覧や機能別条件は確認できない。（出典: https://huggingface.co/google/gemma-4-E2B）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの例では `pip install -U transformers accelerate` の後、`AutoProcessor.from_pretrained("google/gemma-4-E2B")` と `AutoModelForMultimodalLM.from_pretrained("google/gemma-4-E2B", device_map="auto")` でモデルを読み込む。モデルカードにはprocessorを使った入力処理と `model.generate` による生成例も掲載されている。モデルを実行環境に用意した後の完全オフライン利用や、投稿記載のエージェントとの接続手順は確認できない。

## 変更履歴

- 2026-12-25: 初回登録
