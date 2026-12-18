---
name: "TontaubeV1.1-int4"
genre: "tts-audio"
url: "https://huggingface.co/TontaubeAI/TontaubeV1.1-int4"
model: "TontaubeAI/TontaubeV1.1-int4"
license: "other"
downloads: 839
likes: 52
created: "2026-11-10"
updated: "2026-12-04"
flags: ["unverified"]
risk_notes: "ライセンスは Tontaube Community Model License 1.0 で、オープンソースライセンスではない。モデルカードの手順は推論サーバー v1.4.1 を指定する一方、公式GitHub READMEは v1.0.0 のリリースを対象とし、異なる環境要件を記載している。対象リリースを混在させないこと。"
type: "model"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/ai_hakase_/status/2121907822761750795"]
fetched_at: "2026-12-18T15:14:43Z"
---

# TontaubeV1.1-int4

## 出来ること

- 配布者は表現豊かな音声合成、音声クローニング、長文生成、低遅延ストリーミング向けの多言語TTSとして説明している。4-bit版で、NVIDIA Ampere以降のbf16対応GPUまたは条件を満たすx86-64 Linux CPUでの実行を記載。生成ではテキストの欠落・反復・改変や早期／遅延終了が起こり得ると明記されている。

## 目的・背景

- TontaubeV1.1の4-bitリリースで、公式推論サーバーの既定モデル。

## 収録ファイル

- モデルカード記載の構成は cb0～cb3、int4、vibevoice_adapter.pt。配布者によると、int4以下に4つの予測器の量子化層があり、各codebookディレクトリに残りの重み・実行設定・tokenizerファイルを含む。DualCodec、W2V-BERT、VibeVoiceの重みは同梱されず、推論環境が上流から取得する。

## 実行条件

- モデルカードの手順は Python 3.12 を指定。NVIDIA Ampere以降かつbf16対応GPUではロード時約4 GiB、ピーク約6.5 GiBのGPUメモリと記載。CPU実行はx86-64 Linux、AVX2・FMA・F16CおよびC++コンパイラが条件。サーバーはモデルと固定ランタイム依存関係を初回起動時にローカルキャッシュへ取得する。

対応言語: TTS出力は英語・ドイツ語が主要言語。スペイン語、フランス語、イタリア語、オランダ語、ポルトガル語も対応と配布者が記載。後者5言語はネイティブ話者評価がなく、比較品質の主張はない。（出典: https://huggingface.co/TontaubeAI/TontaubeV1.1-int4）
日本語対応: モデルカードに日本語対応の記載は確認できず、対応の有無は不明。（出典: https://huggingface.co/TontaubeAI/TontaubeV1.1-int4）

## 使い方

- モデルカード記載の手順は `git clone --branch v1.4.1 --depth 1 https://github.com/craitech/tontaube.git`、`cd tontaube`、`uv run --python 3.12 --frozen tontaube serve`。または Python 3.12 で `pip install tontaube` の後に `tontaube serve`。API起動後、`POST http://127.0.0.1:8080/predict` に `{"text":"Welcome to Tontaube.","language":"english","tag":"conversational","format":"wav"}` を送り、応答の `audio_b64` をデコードしてWAVに保存する例がある。音声クローニングではクリーンな単一話者音声約5～60秒を `voice_audio_b64` として送る例を記載。

## 変更履歴

- 2026-12-18: 初回登録
