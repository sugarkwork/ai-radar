---
name: "Haas-ja-v1.5"
genre: "other"
url: "https://huggingface.co/third-intelligence/Haas-ja-v1.5"
license: "apache-2.0"
model: "third-intelligence/Haas-ja-v1.5"
downloads: 3858
likes: 36
created: "2026-12-11"
updated: "2026-12-18"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/nagi_aiwatch/status/2133935730997211217"]
fetched_at: "2026-12-23T10:33:15Z"
---

# Haas-ja-v1.5

## 出来ること

- 日本語音声の文字起こし。配布元によると、録音の一括処理、ライブ文字起こし、発話を忠実に残す verbatim と言い直し等を省く intended の切り替え、登録話者への集中認識、固有名詞の辞書登録に対応する。話者ラベル付けには別のモデルが必要。実用性・再現性は未確認（unverified）。

## 目的・背景

- FastConformer と TDT デコーダーを用いた約629Mパラメータの音声認識モデル。配布元は公開日本語評価セットで重み付き CER strict 5.11% と報告している。独立実測は未実施。出典 https://huggingface.co/third-intelligence/Haas-ja-v1.5

## 収録ファイル

- モデルカードは config.yaml に構成情報があると説明している。推論 API は別の Haas-ASR リポジトリで提供される。

## 実行条件

- 配布元の説明では Python 3.11以降、NeMo 2.7。CUDA、Apple Silicon の MPS、CPU を利用可能。入力は16 kHz モノラル。端末向け別配布版の条件は各配布先を参照。Apache-2.0。

対応言語: 音声認識は日本語。その他の言語の対応は不明。（出典: https://huggingface.co/third-intelligence/Haas-ja-v1.5）
日本語対応: 日本語音声認識に対応。（出典: https://huggingface.co/third-intelligence/Haas-ja-v1.5）

## 使い方

- 配布元の手順に従い `pip install "haas-asr @ git+https://github.com/third-intelligence/Haas-ASR.git"` でライブラリを導入する。`haas_asr.load_model("third-intelligence/Haas-ja-v1.5", device="auto")` で読み込み、`haas_asr.fast.accelerate(model)` と `haas_asr.load_audio("example.wav")` を使用して推論する。長時間録音には `transcribe_longform` を使用する。依存関係の固定にはリポジトリを取得して `uv sync` を実行する方法が案内されている。

## 変更履歴

- 2026-12-23: 初回登録
