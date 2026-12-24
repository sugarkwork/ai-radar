---
name: "NeuTTS Mini 1"
genre: "tts-audio"
url: "https://huggingface.co/neuphonic/neutts-mini-1"
model: "neuphonic/neutts-mini-1"
license: "other"
flags: ["unverified"]
risk_notes: "速度・誤り率の比較値は配布者による報告で、独立検証ではない。性能表は43台のAndroid端末で短い英語文5件を測定し、旧版の16M音声デコーダーを使用したと記載されている。"
downloads: 3506
likes: 174
created: "2026-12-15"
updated: "2026-12-22"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2135999190866006319"]
fetched_at: "2026-12-24T17:16:40Z"
---

# NeuTTS Mini 1

## 出来ること

- テキストから音声を合成する。公式モデルカードには、音声ストリーミング、単語ごとのタイミング出力、短い録音からの音声クローニングが記載されている。音声出力はモノラル24 kHz。

## 目的・背景

- Neuphonicが端末上で動作する小型音声合成モデルとして公開。カード記載ではCPUで動作し、GPUとPyTorchは不要。Apple端末ではNeural Engineも利用できる。速度・誤り率の比較値は配布者による特定条件下の報告。

## 収録ファイル

- 常時利用するGGUFのバックボーンとデコーダー、クローニング用音声エンコーダー、Apple Neural Engine用モデル、日本語辞書、設定・チェックサムファイルを案内。用途に応じてPythonパッケージまたはリポジトリのスクリプトが必要なファイルを取得する。

## 実行条件

- 公式カード記載のPython環境はmacOS 13以降のApple silicon、Linux x86-64/ARM64、64-bit Windows。Intel/AMDではAVX2、Linux ARMではArmv8.2のdot productおよびhalf-precision命令が必要。Python導入にはnumpy、soundfile、huggingface_hubが必要。モデルファイルの取得にはHugging Faceアカウントで条件に同意し、ログインまたは読み取り権限付きトークンを用意する。

対応言語: 音声合成の対応言語は英語、フランス語、ドイツ語、スペイン語、ポルトガル語、イタリア語、韓国語、中国語、日本語。（出典: https://huggingface.co/neuphonic/neutts-mini-1）
日本語対応: 日本語テキストからの音声合成に対応。日本語辞書は初回利用時に取得する。（出典: https://huggingface.co/neuphonic/neutts-mini-1）

## 使い方

- Pythonでは`pip install neutts`後に`NeuTTSMini()`を初期化し、`infer()`で音声を生成する。`infer_stream()`で分割出力、`infer_with_words()`で単語タイミングを取得できる。別言語の指定例は`language="de"`。クローニングには録音と発話内容のテキストが必要で、配布者は話者の許可を得るよう案内している。Swift、Android、C/C++向けには公式リポジトリのruntimeガイド等を参照。

## 変更履歴

- 2026-12-24: 初回登録
