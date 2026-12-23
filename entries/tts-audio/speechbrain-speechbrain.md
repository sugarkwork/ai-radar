---
name: "SpeechBrain"
genre: "tts-audio"
url: "https://github.com/speechbrain/speechbrain"
repo: "speechbrain/speechbrain"
license: "Apache-2.0"
language: "Python"
stars: 11996
forks: 1787
open_issues: 234
size_kb: 104720
created: "2020-04-28"
updated: "2026-11-25"
archived: false
commits_30d: 1
commits_90d: 14
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134044282961231970"]
fetched_at: "2026-12-23T12:49:34.352400+00:00"
---

# SpeechBrain

## 出来ること

- PyTorchベースの音声・テキスト処理ツールキット。READMEでは音声認識、話者認識、音声強調、音声分離を挙げている。学習レシピと事前学習済みモデルの推論インターフェースを提供する。

## 目的・背景

- 会話AIの研究、試作、教育向けに、音声処理と自然言語処理の技術を組み合わせるための基盤。

## 依存関係

- PyTorchを使用。ソースからの導入手順ではrequirements.txtをインストールする。

## 実行条件

- Pythonとpipを使用する。掲載された推論例ではHugging Face上の事前学習済みモデルを指定する。必要なGPU・メモリ量やOS条件は添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install speechbrain` を実行。
2. Pythonで `import speechbrain as sb` を実行。
3. 音声認識の例は `from speechbrain.inference import EncoderDecoderASR` で読み込み、`EncoderDecoderASR.from_hparams(source="speechbrain/asr-conformer-transformerlm-librispeech", savedir="pretrained_models/asr-transformer-transformerlm-librispeech")` でモデルを取得する。返されたモデルの `transcribe_file` に音声ファイルのパスを渡す。

## 変更履歴

- 2026-12-23: 初回登録
