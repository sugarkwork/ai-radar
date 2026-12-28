---
name: "Koyori-TTS Nano"
genre: "tts-audio"
url: "https://github.com/yossy79/Koyori-TTS-Nano"
repo: "yossy79/Koyori-TTS-Nano"
license: "Apache-2.0"
stars: 144
language: "C"
created: "2026-12-17"
updated: "2026-12-26"
forks: 8
open_issues: 0
commits_30d: 32
commit_cadence: "daily"
commits_90d: 32
size_kb: 8205
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された性能値（Atom S3Rで2.58倍速）はREADMEが示す測定結果であり、独立した実測ではありません。READMEはメモリ使用量の詳細をTECHNICAL.mdに案内していますが、その資料は今回の確認対象に含まれていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/alfredplpl/status/2137424674741215660"]
fetched_at: "2026-12-28T20:43:43.619411+00:00"
---

# Koyori-TTS Nano

## 出来ること

- ESP32、ESP32-C3、ESP32-S3、ESP32-P4、PCおよびブラウザで日本語音声を合成するエンジン。話者はKoyori。READMEによると、Arduino環境ではかな・カナ・英数字・対応記号を入力でき、ブラウザ版では漢字の読みを推定する。出力は24 kHz、16ビットモノラル。ArduinoではM5Unified、標準I2S、PCMコールバックに対応すると記載されている。

## 目的・背景

- 短文向けの日本語音声合成を、対応マイコンやPC、ブラウザ上で利用するためのプロジェクト。READMEは64音素までの短文を対象としていると説明している。

## 依存関係

- READMEには、Atom S3RとEcho BaseでM5UnifiedおよびM5GFXをインストールする案内がある。ブラウザ版は展開したZIP内のindex.htmlを開いて実行する。ソースからArduino用ZIPを作る場合はPython 3が必要と記載されている。

## 実行条件

- Arduino IDEではリリース添付のKoyoriNano-2.0.3.zipを使用する。PlatformIOのシリアル入力デモでは対象ボードに応じて環境名を指定してビルドし、USBシリアルでUTF-8の文を改行区切りで送る。ブラウザ版はZIPを展開してindex.htmlを開き、「合成して再生」を押す。READMEによるとブラウザ版の入力文と生成音声は端末内で処理される。

対応言語: 日本語の音声合成。ブラウザ版は漢字の読み推定を含む。Arduino/ESP32向け入力はかな・カナ・英数字・対応記号。（出典: https://github.com/yossy79/Koyori-TTS-Nano）
日本語対応: 日本語入力の音声合成に対応。Arduino/ESP32向けはかな・カナ等、ブラウザ版は漢字の読み推定も対応。（出典: https://github.com/yossy79/Koyori-TTS-Nano）

## 最短手順

- Arduino IDEではリリース添付のKoyoriNano-2.0.3.zipを利用し、README掲載の例のようにKoyoriNanoM5とKoyoriNanoを初期化してvoice.say("こんにちは、こよりです。")を呼び出す。ブラウザでは配布ZIPを展開し、index.htmlを開いて「合成して再生」を押す。

## 変更履歴

- 2026-12-28: 初回登録
