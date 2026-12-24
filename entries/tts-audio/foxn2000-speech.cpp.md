---
name: "speech.cpp"
genre: "tts-audio"
url: "https://github.com/foxn2000/speech.cpp"
repo: "foxn2000/speech.cpp"
license: "MIT"
stars: 8
language: "C++"
created: "2026-10-30"
updated: "2026-12-18"
forks: 1
open_issues: 0
commits_30d: 43
commit_cadence: "daily"
commits_90d: 100
size_kb: 7631
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Holy_fox_LLM/status/2133780521650204857"]
fetched_at: "2026-12-24T12:26:58.146327+00:00"
---

# speech.cpp

## 出来ること

- C++製のspeech.cppで、テキスト音声合成、録音・マイク音声の認識、音声区間検出、話者ダイアライゼーション、音声強調を行う。READMEのモデル一覧には、日本語対応のHaas認識モデルとhaas-ja-v1.5（ファイル指定）が掲載されている。

## 目的・背景

- 音声モデルをローカルコンピューターで実行するためのコマンドラインツールspeechとライブラリlibspeechを提供する。READMEではggml経由でCPU、Metal、Vulkanを利用すると説明している。

## 依存関係

- READMEはggmlを実行基盤として記載。インストール手順ではPythonやCUDAは不要と説明している。

## 実行条件

- README記載の対象はmacOS（Apple Silicon）、Linux（x86-64）、Windows（x64）、ブラウザー（WebAssembly）。LinuxではVulkan loaderがある場合にVulkan版、ない場合にCPU版を取得すると説明されている。モデルは初回利用時に名前で取得する方式。

対応言語: READMEのHaas認識モデルは日本語（ja）対応として掲載。haas-ja-v1.5はファイル指定で利用するモデルとして記載されている。（出典: https://github.com/foxn2000/speech.cpp）
日本語対応: 音声認識モデルHaasの対応言語として日本語（ja）を記載。haas-ja-v1.5はファイル指定で利用する案内。（出典: https://github.com/foxn2000/speech.cpp）

## 最短手順

- READMEのQuick startでは、インストール後に `speech tts qwen3-tts-0.6b --voice ryan -o hello.wav "Hello."` で音声合成し、`speech asr qwen3-asr-0.6b hello.wav` で認識、`speech serve --open` でモデル選択用ページを開く手順を示している。Haas v1.5はモデル一覧でファイル指定のモデルとして案内されている。

## 変更履歴

- 2026-12-24: 初回登録
