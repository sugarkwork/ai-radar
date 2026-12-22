---
name: "NeuTTS"
genre: "tts-audio"
url: "https://github.com/neuphonic/neutts"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は47M parametersと記載。READMEはMini 1の音声モデルを約37Mとし、音声への変換部分を除外している。 元投稿の47Mに対し、READMEではMini 1の音声モデルを約37Mとし、音声変換部分を含めていない。47Mの集計範囲は不明。Mini 1のライセンスはREADME上でNeuTTS Open License 1.0。具体的な利用許諾条件は添付資料から確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "neuphonic/neutts"
stars: 6351
forks: 657
open_issues: 37
size_kb: 14919
language: "C++"
created: "2025-10-02"
updated: "2026-12-22"
archived: false
license: "unknown"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/akshay_pachaar/status/2135386073656131978"]
fetched_at: "2026-12-22T15:03:32.942934+00:00"
---

# NeuTTS

## 出来ること

- NeuTTS Mini 1は端末内で音声を生成する。READMEによるとストリーミング出力、単語時刻の取得、数秒の録音を用いた声の複製、数字・日付・時刻・価格の読み上げに対応する。声の複製には話者の許可が必要。

## 目的・背景

- スマートフォンやPCに音声合成を組み込むためのモデルと実行コード。作者は43台のAndroid端末で短い英語5文を測定し、最初の音声までの中央値を47 msと報告している。測定には旧16M音声デコーダーを使用した。

## 依存関係

- Pythonの小規模インストールではnumpy、soundfile、huggingface_hubを使用する。Mini 1はPyTorchやGPUを必要としない。モデル取得にはHugging Faceの利用条件への同意と読み取りトークンが必要。日本語では107 MBの辞書も使用する。

## 実行条件

- Python版はApple silicon搭載macOS 13以降、Linux x86-64/ARM64、64ビットWindows。Intel/AMDではAVX2が必要。ARM Linuxでは所定のArmv8.2命令が必要。Android版はAndroid 7以降の64ビットARM、iOS版はiOS 16以降。

対応言語: Mini 1の音声合成は英語、フランス語、ドイツ語、スペイン語、ポルトガル語、イタリア語、韓国語、中国語、日本語。2Eは英語。（出典: https://github.com/neuphonic/neutts）
日本語対応: Mini 1の日本語音声合成に対応。日本語辞書107 MBが必要。（出典: https://github.com/neuphonic/neutts）

## 最短手順

- Mini 1のモデルページで利用条件に同意し、読み取りトークンをHF_TOKENに設定するか、初回実行時の入力に従う。`pip install neutts` を実行する。Pythonで `from neutts import NeuTTSMini`、`import soundfile as sf`、`tts = NeuTTSMini()`、`sf.write("hello.wav", tts.infer("Hello from my own computer."), tts.sample_rate)` の順に実行する。

## 変更履歴

- 2026-12-22: 初回登録
