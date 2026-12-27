---
name: "Cohere Transcribe in Rust"
genre: "other"
url: "https://github.com/second-state/cohere_transcribe_rs"
repo: "second-state/cohere_transcribe_rs"
stars: 126
forks: 15
open_issues: 4
size_kb: 833
language: "Rust"
created: "2026-03-26"
updated: "2026-12-10"
archived: false
license: "Apache-2.0"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/learn_any_subj/status/2131763812483350960"]
fetched_at: "2026-12-27T08:49:23.727001+00:00"
---

# Cohere Transcribe in Rust

## 出来ること

- Cohere Transcribe 2.0の0.5B・2Bモデルを使って音声を文字起こしするCLIと、OpenAI互換APIサーバーを提供する。READMEではアラビア語、ドイツ語、ギリシャ語、英語、スペイン語、フランス語、イタリア語、日本語、韓国語、オランダ語、ポーランド語、ポルトガル語、ベトナム語、中国語への対応、言語自動検出、単語タイムスタンプを説明している。

## 目的・背景

- Cohere Transcribe 2.0の音声認識モデルをRustから利用できるようにする実装。READMEによると、ビルドと実行にPythonやPyTorchは不要。

## 依存関係

- 実行にはREADME記載のモデルファイル（config.json、processor_config.json、tokenizer.json、model.safetensors）が必要。ソースからビルドする場合はRust stableが必要で、libtorchバックエンドではlibtorch、macOS Apple SiliconのMLXバックエンドではCMakeとXcodeのMetal toolchainが必要。

## 実行条件

- README記載の配布バイナリはmacOS 14以降のApple Silicon、Linux x86_64、Linux aarch64（SVE対応）向け。バックエンドはmacOS Apple SiliconでMLX（Apple GPU）またはlibtorch（CPU）、Linuxでlibtorch（CPU）。モデル実行時のRAM目安は0.5Bモデルが約4 GB、2Bモデルが約13 GB。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、対応OS用のGitHub Releasesバイナリを取得し、Hugging Face Hub CLIでCohereLabs/cohere-transcribe-2.0-nanoをmodels/cohere-transcribe-2.0-nanoへダウンロードして、`./transcribe --model-dir models/cohere-transcribe-2.0-nano sample2.wav`を実行する。APIサーバーは`./transcribe-server --model-dir models/cohere-transcribe-2.0-nano --port 8080`で起動する。

## 変更履歴

- 2026-12-27: 初回登録
