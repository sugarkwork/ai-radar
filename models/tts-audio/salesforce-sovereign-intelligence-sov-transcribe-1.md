---
name: "SOV-Transcribe-1"
genre: "tts-audio"
url: "https://huggingface.co/salesforce-sovereign-intelligence/SOV-Transcribe-1"
model: "salesforce-sovereign-intelligence/SOV-Transcribe-1"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "具体的なGPU要件はモデルカードの確認範囲では特定できず、実行環境の適合性は不明。"
downloads: 1470
likes: 81
created: "2026-11-10"
updated: "2026-11-11"
type: "model"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/ai_hakase_/status/2121786525830529508"]
fetched_at: "2026-12-17T02:46:41Z"
---

# SOV-Transcribe-1

## 出来ること

- モデルカードは、非ストリーミング音声認識（ASR）用として、音声の文字起こしに加え、自然言語の指示で逐語・整文、句読点、大文字小文字、数値表記などを制御できると説明している。名前や専門用語などの文脈情報を与える使い方も記載されている。これらは提供者の説明であり、独立した性能評価ではない。

## 目的・背景

- Salesforceが、音声データと文字起こしの挙動を自ら管理する用途向けのオープンウェイトモデルとして公開。カード記載では合計26.6B（有効4.6B）パラメータで、16 kHz音声を入力し、最大30分の音声に対応（testedとの記述）。

## 収録ファイル

- 公式リポジトリにはsafetensors形式の重み、設定・tokenizer・processor関連ファイル、Transformers向けの実装コードとvLLMプラグインがある。リポジトリ表示の容量は約53.3 GB。

## 実行条件

- モデルカードのTransformers向け依存関係は `transformers>=5.19,<5.23`、`torch`、`librosa`、`accelerate`。音声を16 kHz・モノラルで読み込み、Transformersでモデルとprocessorをロードする例がある。例では `trust_remote_code=True` を使う。vLLM向けにはリポジトリ内プラグインの手順が記載されている。

対応言語: モデルカード記載の音声認識対応言語は英語、フランス語、ドイツ語、スペイン語、イタリア語、ポルトガル語、オランダ語。日本語対応の明示は確認できない。（出典: https://huggingface.co/salesforce-sovereign-intelligence/SOV-Transcribe-1）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では `AutoProcessor.from_pretrained(model_id, trust_remote_code=True)` と `AutoModelForMultimodalLM.from_pretrained(model_id, trust_remote_code=True, device_map="auto")` でロードする。`librosa.load(file, sr=16000, mono=True)` で音声を読み込み、`processor.apply_transcription_request(audio)`、`model.generate(...)`、`processor.batch_decode(...)` の順に文字起こしする。複数ファイルをまとめて処理する例も掲載されている。

## 変更履歴

- 2026-12-17: 初回登録
