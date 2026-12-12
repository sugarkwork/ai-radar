---
name: "sherpa-onnx"
genre: "tts-audio"
url: "https://github.com/k2-fsa/sherpa-onnx"
repo: "k2-fsa/sherpa-onnx"
license: "Apache-2.0"
language: "C++"
created: "2022-09-01"
updated: "2026-12-12"
forks: 2003
open_issues: 686
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 21095
archived: false
stars: 16584
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/0xclayo/status/2119392561903145444"]
fetched_at: "2026-12-12T07:45:34.063618+00:00"
---

# sherpa-onnx

## 出来ること

- 公式READMEによると、ローカルで音声認識（ストリーミング・非ストリーミング）、音声合成、話者ダイアライゼーション・識別・検証、音声言語識別、音声タグ付け、VAD、音声強調、キーワードスポッティング、音源分離、強制アラインメントを実行できる。READMEにはLinux、macOS、Windows、Android、iOS、HarmonyOS、WebAssemblyなどの対応環境も記載されている。

## 目的・背景

- 音声処理機能をローカルで実行するためのリポジトリ。機能・環境の説明は公式READMEに基づく。

## 依存関係

- READMEに記載された対応環境・APIは複数あるが、個別機能の依存関係はここで確認したREADME抜粋からは特定できない。

## 実行条件

- READMEには各種OS、CPUアーキテクチャ、NPU、API言語の対応表がある。個別の機能を動かす際のモデルや設定などの条件は、このREADME抜粋だけでは特定できない。

対応言語: 音声認識の対応言語はモデルによって異なる。READMEでは、WebAssemblyの例として中国語・英語・広東語に対応するモデルや、中国語・英語・韓国語・日本語・広東語に対応するSenseVoiceを挙げている。（出典: https://github.com/k2-fsa/sherpa-onnx）
日本語対応: 日本語はSenseVoiceを使うWebAssemblyのVAD＋音声認識の例で対応言語として明記されている。他モデル・機能全般の日本語対応は、このREADME抜粋からは確認できない。（出典: https://github.com/k2-fsa/sherpa-onnx）

## 最短手順

- 添付READMEに具体的な導入・実行手順は含まれていないため記載なし。

## 変更履歴

- 2026-12-12: 初回登録
