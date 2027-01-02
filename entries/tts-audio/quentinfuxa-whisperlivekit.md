---
name: "WhisperLiveKit"
genre: "tts-audio"
url: "https://github.com/QuentinFuxa/WhisperLiveKit"
repo: "QuentinFuxa/WhisperLiveKit"
license: "Apache-2.0"
stars: 11516
language: "Python"
created: "2024-12-19"
updated: "2027-01-01"
forks: 1202
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 52878
archived: false
flags: ["unverified"]
risk_notes: "READMEに言語一覧の参照先はあるが、その一覧の内容は提示資料に含まれないため、日本語を含む対応言語の範囲は未確認。リアルタイム性能や認識精度はREADMEの説明であり、独立した実測結果ではない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/awe0_io/status/2130271352120807810"]
fetched_at: "2027-01-02T02:01:52.019461+00:00"
---

# WhisperLiveKit

## 出来ること

- READMEでは、self-hostedの音声認識パイプラインとして、リアルタイム文字起こし、音声ファイルの文字起こし、SRT字幕生成を案内している。話者ダイアライゼーション、翻訳、OpenAI互換REST API、Deepgram互換WebSocket、Wyoming、MCP連携なども記載されている。

## 目的・背景

- READMEは、通常のWhisperを短い音声チャンクごとに処理すると文脈が失われたり単語の途中で切れたりする課題を挙げ、増分処理とバッファリングを使う構成を説明している。低遅延などの性能表現はREADMEの説明に基づく。

## 依存関係

- READMEにはPython 3.11–3.13のバッジがあり、基本導入例は`pip install whisperlivekit`。MLX、Cohere、FunASR、CPU PyTorch、CUDA、翻訳、話者ダイアライゼーションなどの任意依存セットも案内されている。選択するバックエンドや機能により追加依存が異なる。

## 実行条件

- サーバー起動例は`wlk --model base --language en`。サーバーを使わないファイル文字起こしには`wlk transcribe meeting.wav`、SRT出力には`wlk transcribe --format srt podcast.mp3 -o podcast.srt`が記載されている。Apple Silicon向けMLXやCUDA向け構成など、バックエンド別の条件がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install whisperlivekit`で導入する。2. `wlk --model base --language en`でサーバーを起動する。3. 音声ファイルだけを処理する場合は`wlk transcribe meeting.wav`を実行する。言語一覧はREADMEが参照する`whisperlivekit/whisper/tokenizer.py`で確認する案内がある。

## 変更履歴

- 2027-01-02: 初回登録
