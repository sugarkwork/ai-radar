---
name: "TontaubeV1.1"
genre: "tts-audio"
url: "https://huggingface.co/TontaubeAI/TontaubeV1.1"
model: "TontaubeAI/TontaubeV1.1"
license: "other"
downloads: 242
likes: 14
created: "2026-11-10"
updated: "2026-12-04"
flags: ["unverified"]
risk_notes: "日本語対応は一次資料で確認できない。ライセンスはTontaube Community Model License 1.0で、適用対象ファイルはCOVERED_FILES.mdに定められている。第三者由来のファイルには別ライセンスも適用されるため、利用前に対象ファイルと条件を確認すること。"
type: "model"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/ai_hakase_/status/2121907822761750795"]
fetched_at: "2026-12-18T15:14:49Z"
---

# TontaubeV1.1

## 出来ること

- モデルカードは、参照音声による声のクローン、長文生成、WAV生成、MP3またはOpusのストリーミング、および話速・間・ピッチなど5項目の調整機能を記載している。これらは作者による機能説明であり、独立した性能評価ではない。カードは英語の読み上げ評価が声の類似性、全般的な音質、多言語品質、長文の連続性、ストリーミング品質を確立するものではないと説明している。

## 目的・背景

- 作者は表現力のある音声合成、声のクローン、長文生成、低遅延ストリーミングを用途として挙げている。これは作者の説明であり、独立した性能評価として扱わない。

## 収録ファイル

- 配布元のモデルカードによると、このリポジトリはbf16フル精度重みを含み、cb0/～cb3/のコードブック、controls.json、cb0_ctc.pt、vibevoice_adapter.ptなどを掲載する。Hugging Face上の表示サイズは6.4 GB。DualCodec、W2V-BERT、VibeVoiceの重みは同梱されず、推論環境が固定された上流リビジョンから取得する。

## 実行条件

- モデルカード掲載のフル精度手順は、推論リポジトリのv1.4.1、Python 3.12、VRAM 24 GiB以上のNVIDIA GPUとvLLMバックエンドを指定している。公式推論リポジトリのREADMEにはLinux、Python 3.12、NVIDIA GPUを前提とする要件が記載され、ネイティブWindows、macOS、CPUのみのvLLM推論はサポート対象外としている。カード記載のモデルと推論コードの版を組み合わせること。

対応言語: モデルカードに記載されたTTS言語は英語、ドイツ語、スペイン語、フランス語、イタリア語、オランダ語、ポルトガル語。英語とドイツ語が主言語で、他の5言語はネイティブ話者による評価が未実施とされる。（出典: https://huggingface.co/TontaubeAI/TontaubeV1.1）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載の手順は、`git clone --branch v1.4.1 --depth 1 https://github.com/craitech/tontaube.git`、`cd tontaube`、`TTS_BACKEND=vllm uv run --python 3.12 --frozen --extra vllm tontaube serve`でサーバーを起動する。次に`POST http://127.0.0.1:8080/predict`へJSONを送り、応答の`audio_b64`をBase64デコードしてWAVに保存する。例として`{"text":"Welcome to Tontaube.","language":"english","tag":"conversational","format":"wav"}`が掲載されている。これは資料にある手順であり、この確認では実行していない。

## 変更履歴

- 2026-12-18: 初回登録
