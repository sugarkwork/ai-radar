---
name: "AudioSeal"
genre: "tts-audio"
url: "https://github.com/facebookresearch/audioseal"
repo: "facebookresearch/audioseal"
stars: 816
forks: 111
open_issues: 26
size_kb: 63125
language: "Python"
created: "2024-01-26"
updated: "2026-12-17"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 12
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2121543562789536067"]
fetched_at: "2026-12-21T07:32:09.797198+00:00"
---

# AudioSeal

## 出来ること

- 音声波形に透かしを埋め込み、検出確率を取得する。低レベルAPIではフレームごとの検出結果を取得できる。任意の16ビットメッセージも埋め込める。

## 目的・背景

- 長い音声や編集済み音声のどの区間に透かしがあるかを調べるための技術。透かしを埋め込んでいない音声のAI生成判定を保証するものではない。

## 依存関係

- PyTorch 1.13.0以上、OmegaConf、NumPy。ストリーミングにはeinopsも必要。

## 実行条件

- Python 3.8以上。ストリーミングはPython 3.10以上。入力波形はバッチ・チャネル・サンプルの形状とし、モデルが想定するサンプリング周波数に合わせる。READMEでは標準モデルに16/24 kHzを挙げている。コードとモデル重みはMITライセンスと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install audioseal` で導入する。`from audioseal import AudioSeal` を実行し、`model = AudioSeal.load_generator("audioseal_wm_16bits")`、`model.eval()` で生成器を読み込む。入力波形 `wav` に対し `watermarked_audio = wav + model.get_watermark(wav)` とする。`detector = AudioSeal.load_detector("audioseal_detector_16bits")` を読み込み、`result, message = detector.detect_watermark(watermarked_audio)` で検出結果を取得する。

## 変更履歴

- 2026-12-22: 初回登録
