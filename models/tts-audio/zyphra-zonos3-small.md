---
name: "ZONOS3-Small"
genre: "tts-audio"
url: "https://huggingface.co/Zyphra/ZONOS3-Small"
model: "Zyphra/ZONOS3-Small"
license: "apache-2.0"
downloads: 1126
likes: 136
created: "2026-12-17"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "日本語を含むTTS出力の対応言語は、確認した公式資料から明確に特定できない。READMEはASRを100以上の言語、音声翻訳を195言語、音声正規化を43言語と記載しているが、これらをTTS対応言語の根拠にはできない。q8の実行条件はH100 80 GBで約73 GiB VRAMと記載。実環境での動作・必要量は未確認。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/petercat721/status/2135687563973186016"]
fetched_at: "2026-12-23T23:38:12Z"
---

# ZONOS3-Small

## 出来ること

- 公式資料では、ZONOS3-SmallはTTS、ASR、音声理解を1つのモデルで扱う。TTSでは文章による声の設計や、`[laughs]`、`[dog barking in the background]` のようなインライン指示を例示している。これは作者の説明であり、独立した性能検証ではない。

## 目的・背景

- Zyphraは、TTS・ASR・音声理解を単一モデルに統合した音声言語モデルとして公開。合計61B、トークンごとの有効パラメータ3.9BのMoEと説明している。Zyphraの評価記事はZTTS2-Evalの35言語cleanセットでWER 4.84%と報告。Big Bench Audioは単体79.4%、Qwen4-35B-A3Bとの組み合わせで99.1%と報告している。いずれも作者による評価結果で、独立実測ではない。

## 収録ファイル

- 公式Hugging Faceリポジトリにモデルカードと重みがあり、公式GitHubリポジトリに推論エンジン、サーバー、Pythonライブラリ、Web StudioのREADMEがある。READMEによれば、Hugging FaceリポジトリにはTransformersチェックポイントとネイティブ形式のアーティファクトが含まれる。Hugging Faceページのライセンス表記はApache-2.0。

## 実行条件

- 公式README記載の条件はLinux x86-64、Python 3.12以上、NVIDIA Driver 570以上（CUDA 12.8互換）。q8はH100 80 GB 1基で約73 GiB VRAM、bf16はH100 80 GB 2基。q8重みのディスク容量は約65 GiB。実際の起動・実行は未確認。

対応言語: 公式READMEはASRが100以上の言語、音声翻訳が195言語に対応すると記載。TTS出力の対応言語数・一覧は確認した資料に明記なし。（出典: https://github.com/Zyphra/ZONOS3-Small）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの例では、リポジトリを取得し、`uv venv --python 3.12`、`uv pip install -e ".[server]"` で導入する。`zonos3-serve --devices 0 --port 8000` でサーバーを起動し、`GET /health` が準備完了を示した後、`POST /v1/audio/speech` にテキストを送って音声を生成する。ASRは`/v1/audio/transcriptions`、音声を含む質問は`/v1/chat/completions`を利用する。いずれも公式READMEの掲載手順であり、実行確認はしていない。

## 変更履歴

- 2026-12-23: 初回登録
