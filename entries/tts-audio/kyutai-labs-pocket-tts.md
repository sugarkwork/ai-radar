---
name: "Pocket TTS"
genre: "tts-audio"
url: "https://github.com/kyutai-labs/pocket-tts"
repo: "kyutai-labs/pocket-tts"
license: "MIT"
stars: 10713
language: "Python"
created: "2026-01-07"
updated: "2026-12-18"
forks: 1157
open_issues: 88
commits_30d: 20
commit_cadence: "daily"
commits_90d: 83
size_kb: 2068
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2122581753449845217"]
fetched_at: "2026-12-22T16:12:05.085590+00:00"
---

# Pocket TTS

## 出来ること

- Kyutai公式READMEは、CPU上で動作する軽量なテキスト音声合成（TTS）アプリケーションと説明している。Python APIとCLI、音声ストリーミング、音声クローニング、長文入力への対応を掲げている。CPUでの速度や初回音声チャンクの遅延などの数値はREADME記載の性能説明であり、ここでは独立実測値として扱わない。

## 目的・背景

- GPUやTTSモデルを提供するWeb APIに頼らず、CPU上で音声を生成できるようにすることをREADMEで目的として説明している。

## 依存関係

- Pythonで使う場合はPython 3.10〜3.14およびPyTorch 2.5以上が必要。GPU版PyTorchは不要とREADMEに記載されている。LinuxではCUDA版PyTorchの取得を避けるため、READMEのCPU専用インストール案内を参照するよう案内されている。

## 実行条件

- READMEには、Python CLIのほか、PythonとPyTorchを必要としないLinux・macOS（x86およびARM）・Windows（x86）向けのリリースバイナリが記載されている。x86バイナリは通常AVX2対応CPUが必要で、Linux・Windows向けにはSSE4.2で動くv2アーカイブもある。

対応言語: READMEが列挙する音声合成モデルの言語は英語、フランス語、ドイツ語、ポルトガル語、イタリア語、スペイン語、オランダ語。（出典: https://github.com/kyutai-labs/pocket-tts）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCLI例では、uvを使う場合は `uvx pocket-tts generate`、pipでインストール済みの場合は `pocket-tts generate` を実行すると、既定のテキストと音声で `./tts_output.wav` を生成する。テキストは `--text`、声は `--voice` で指定できる。たとえば `pocket-tts generate --text "Hello world." --voice marius`。READMEは音声ファイルを `--voice` に渡して音声クローニングに使う方法も案内している。

## 変更履歴

- 2026-12-22: 初回登録
