---
name: "Gemma 4 E4B IT"
genre: "other"
url: "https://huggingface.co/google/gemma-4-E4B-it"
model: "google/gemma-4-E4B-it"
license: "apache-2.0"
downloads: 3231366
likes: 2150
created: "2026-03-02"
updated: "2026-11-03"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2122873938698964997"]
fetched_at: "2026-12-23T12:26:25Z"
---

# Gemma 4 E4B IT

## 出来ること

- 公式モデルカードによると、テキスト・画像・音声を入力してテキストを生成する指示調整済みモデル。画像理解、音声認識、文章生成、コード生成などに対応する。音声合成出力は確認できない。E4Bは有効約4.5B、埋め込みを含め約8Bパラメータで、コンテキスト長は128Kトークン。

## 目的・背景

- ローカル環境などでマルチモーダル推論を行うための公開重み。PR #50の投稿者は、埋め込み解析で特定した219個のグリッチトークンに対し、BPEマージ規則253件を削除したと説明している。語彙IDを維持し、該当文字列を構成サブワードへ分割する方式。モデル重みは変更しないとされる。mainの公式履歴でPR #50のマージを確認した。品質改善幅の独立実測は未確認。

## 収録ファイル

- モデル重みはSafetensors形式。tokenizer.json、tokenizer_config.json、モデルカードを収録。PR #50の対象はtokenizer.json。

## 実行条件

- 公式例はPythonのTransformersとAccelerateを使用し、device_map="auto"でロードする。具体的な最低メモリ容量やOS要件はモデルカードから確定できない。Apache 2.0として公開されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- `pip install -U transformers accelerate` を実行し、`from transformers import AutoProcessor, AutoModelForMultimodalLM` を読み込む。`processor = AutoProcessor.from_pretrained("google/gemma-4-E4B-it")` と `model = AutoModelForMultimodalLM.from_pretrained("google/gemma-4-E4B-it", device_map="auto")` で公式例に沿ってロードする。修正履歴は https://huggingface.co/google/gemma-4-E4B-it/discussions/50 を参照。

## 変更履歴

- 2026-12-23: 初回登録
