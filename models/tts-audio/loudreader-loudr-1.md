---
name: "loudr-1"
genre: "tts-audio"
url: "https://huggingface.co/loudreader/loudr-1"
model: "loudreader/loudr-1"
license: "apache-2.0"
downloads: 265
likes: 4
created: "2026-08-22"
updated: "2026-12-27"
flags: ["unverified"]
risk_notes: "英語以外の9言語は作者による聴感評価が未実施で、ネイティブ話者の評価も未確認。日本語対応は公式ページの10言語一覧では確認できない。"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/crazyMLguy/status/2137689373240172942"]
fetched_at: "2027-01-01T18:04:59+00:00"
---

# loudr-1

## 出来ること

- 10言語・64音声の音声合成に対応し、許可を得た音声からのボイス登録にも対応するとモデルページが説明。Python、Swift、Go、Rust、TypeScriptから利用でき、PyTorch、ONNX Runtime、CoreMLのバックエンドが案内されている。作者の測定では、各言語の文を音声認識で採点したWERは3.15%、話者類似度は0.746。これは作者記載の測定値で、聴取者による評価ではない。

## 目的・背景

- ローカル環境での読み上げ、アクセシビリティ、ローカライズ、ゲーム、試作、音声研究を想定したモデル。作者はChatterbox由来で、ローカル推論向けに信号処理経路やバックエンド別の実装を変更したと説明している。

## 収録ファイル

- 合成用のsafetensors重み（747 MB）、64音声のプロファイル、tokenizerなどを掲載。ボイス登録用ファイルやONNX/CoreML用ファイルはバックエンドにより異なり、通常の合成用ダウンロードに登録用重みは含まれない。

## 実行条件

- Pythonの案内例は `pip install "loudkit[torch,audio,hub]"`。初回に合成モデルと音声をダウンロードし、その後はオフラインで動作すると公式READMEが説明。SwiftはCoreML、Go・Rust・TypeScriptはONNX Runtimeを利用する案内がある。ハードウェア別の速度は異なる。

対応言語: English、Spanish、French、German、Italian、Polish、Portuguese、Dutch、Swedish、Danish。（出典: https://huggingface.co/loudreader/loudr-1）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Pythonでは `import loudkit as lk`、`engine = lk.load("loudreader/loudr-1")`、`voice = engine.voice("joe")` の後、`engine.synthesize("Hello from loudkit.", voice, seed=7).save("hello.wav")`。コマンドラインでは `loudkit speak --checkpoint loudreader/loudr-1 --voice joe "Hello from loudkit." -o hello.wav`。

## 変更履歴

- 2027-01-01: 初回登録
