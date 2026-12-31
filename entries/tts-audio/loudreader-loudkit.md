---
name: "loudkit"
genre: "tts-audio"
url: "https://github.com/loudreader/loudkit"
repo: "loudreader/loudkit"
license: "Apache-2.0"
stars: 65
language: "Python"
created: "2026-08-22"
updated: "2026-12-27"
forks: 8
open_issues: 23
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 8
size_kb: 52882
archived: false
flags: ["unverified"]
risk_notes: "READMEによると英語以外の9言語は自動チェックのみで、母語話者による評価は未実施。速度の表はREADME掲載値で、ここでは独立に測定していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ai_hakase_/status/2138261170075074842"]
fetched_at: "2026-12-31T10:52:36.609162+00:00"
---

# loudkit

## 出来ること

- READMEでは、ローカル環境でのテキスト音声合成、音声ストリーミング、音声からの声の登録を案内している。Python、Swift、Go、Rust、TypeScript向けSDKが記載されている。モデルは loudr-1 と loudr-1-turbo。

## 目的・背景

- READMEは「Text-to-speech that runs on your own hardware」と説明し、初回のモデル取得後はオフラインで動作するとしている。

## 依存関係

- Pythonのクイックスタート例は `pip install "loudkit[torch,audio,hub]"`。READMEではGoとRustにマシン上の `libonnxruntime` が必要とされている。各SDKの詳しい要件はREADME内のガイドを参照。

## 実行条件

- README記載ではSwiftはCoreMLを使いmacOS 14またはiOS 17、TypeScriptはNode 20が条件。ほかのバックエンドの全要件はREADME本文の記載範囲では特定できない。初回実行時にモデルをダウンロードすると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのPython CLI例：`pip install "loudkit[torch,audio,hub]"` の後、`loudkit speak --voice joe "Hello from loudkit." --play`。デフォルトでは `out.wav` に保存し、`-o hello.wav` で出力先を指定できる。

## 変更履歴

- 2026-12-31: 初回登録
