---
name: "Basalt-Ada"
genre: "model-serving"
url: "https://github.com/KurrynDev13/Basalt-Ada"
repo: "KurrynDev13/Basalt-Ada"
stars: 632
forks: 65
open_issues: 17
size_kb: 73952
language: "C++"
created: "2026-11-27"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2134870482855817472"]
fetched_at: "2026-12-21T11:57:41.090072+00:00"
---

# Basalt-Ada

## 出来ること

- READMEによると、RTX 40シリーズ向けにローカルでLLMを実行し、OpenAI互換およびAnthropic APIを提供する。Qwen4-35B-A3B、Qwen3.8-27B、DeepSeek-V4.1-Flashなどのモデルが掲載されている。MoEの追加エキスパートをシステムRAMや対応する別GPUに配置できる。

## 目的・背景

- Basalt v0.10.0を基にしたAda Lovelace向けフォーク。sm_89専用CUDAカーネル、KVストリーミング、MTPエキスパートのキャッシュなどを追加したと作者は説明している。

## 依存関係

- NVIDIAドライバーR580以降、CUDA 13 toolkitまたはcuBLASパッケージが必要。ソースビルドにはCMake 3.30以降、Ninja、LinuxではGCC 13以降、WindowsではVisual Studio 2022以降のC++ワークロードを使用する。Python環境はuvで構築する。

## 実行条件

- 主GPUはAda Lovelace（sm_89）。Linux x86-64ではAVX2、WindowsではWindows 10 1903以降のx64が要件。GPUに収まらないエキスパート用のRAMが必要。Linux配布バイナリはglibc 2.38とGLIBCXX_3.4.32を要求し、Ubuntu 22.04では動作しないとREADMEに明記されている。WindowsではCUDA 13のcuBLAS DLLを配置するかtoolkitを導入する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リリースを展開し、展開先で `uv sync`、`bin/basalt doctor` を実行する。READMEの例では `uv tool run --from huggingface-hub hf download jesdga/Qwen4-35B-A3B-Basalt Qwen4-35B-A3B-NVFP4.basalt --local-dir models` で重みを取得する。`basalt_config.json` にモデルパス、alias、gpu、kv、max-context、server.portを設定し、`bin/basalt serve --config basalt_config.json` で起動する。Windowsでは ` .\bin\basalt.exe` を使用する。

## 変更履歴

- 2026-12-22: 初回登録
