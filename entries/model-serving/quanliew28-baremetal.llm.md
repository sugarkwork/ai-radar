---
name: "baremetal.llm"
genre: "model-serving"
url: "https://github.com/quanliew28/baremetal.llm"
flags: ["unverified"]
risk_notes: "READMEは本プロジェクトをalpha版の研究プロジェクトと説明し、bare-metal実機対応はPOCO F3 1機種としている。記載された動作確認・性能値はREADME上の著者報告であり、独立検証ではない。"
repo: "quanliew28/baremetal.llm"
stars: 24
forks: 1
open_issues: 0
size_kb: 7616
language: "Rust"
created: "2026-12-22"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2135268696318984515"]
fetched_at: "2026-12-22T19:06:02.781061+00:00"
---

# baremetal.llm

## 出来ること

- READMEによると、共通のRust推論コアをbare-metalカーネル、Androidアプリ、ホストCLI、QEMUで利用できる。bare-metal構成はXiaomi POCO F3（alioth、Snapdragon 870）向けで、USB経由でRAMに起動し、8コアを使った推論とチャット画面を提供すると説明されている。QEMUはARM64エミュレーション環境で実行する。対応GGUFモデル形式はモデルごとに異なる。

## 目的・背景

- READMEでは、OSを介さずスマートフォン上でLLMを実行する研究プロジェクトおよびearly developer preview（0.1.0-alpha.1）と説明している。bare-metalは特定の1機種向けで、バージョン間で動作が変わる可能性があるとしている。

## 依存関係

- ホスト向けクイックスタートではRust stableが必要。モデル取得・準備スクリプトにはgit、curl、Python 3、CMakeも必要とREADMEに記載されている。QEMU実行にはqemu-system-aarch64が必要。

## 実行条件

- ホストCLIはコンピューター上で実行する。QEMUはqemu-system-aarch64を備えたマシンでARM64環境をエミュレートする。bare-metal実行はXiaomi POCO F3（alioth、Snapdragon 870）向け。AndroidアプリはARM64 Android 8.0以降（API 26以降）と記載され、READMEではPOCO F3でテストしたとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ホストでの例として、READMEは `tools/models/fetch.sh` でモデルを取得・準備し、`cargo build --release -p platform-hosted` を実行した後、`target/release/bmllm run --model models/stories15M-q4_0.gguf --prompt "Once upon a time" -n 64` で推論する手順を掲載している。QEMUでは `tools/qemu-infer.sh` を実行する。READMEはモデル準備スクリプトが数GBをダウンロードすると説明している。

## 変更履歴

- 2026-12-22: 初回登録
