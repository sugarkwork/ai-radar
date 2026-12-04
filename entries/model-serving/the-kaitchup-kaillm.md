---
name: "kaiLLM"
genre: "model-serving"
url: "https://github.com/the-kaitchup/kaiLLM"
repo: "the-kaitchup/kaiLLM"
license: "Apache-2.0"
stars: 15
language: "Python"
created: "2026-11-13"
updated: "2026-11-27"
forks: 1
open_issues: 1
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 4682
archived: false
flags: ["unverified"]
risk_notes: "実行時の動作は独立検証していない。性能値はREADME記載の特定チェックポイント、GPU、バッチ、ビルドでの測定値であり、他の条件での性能を示すものではない。READMEの提示部分からは自然言語の対応範囲を確認できない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/bnjmn_marie/status/2126566551738634686"]
fetched_at: "2026-11-28T20:33:15.722217+00:00"
---

# kaiLLM

## 出来ること

- GGUFおよびkaiPTQモデルをNVIDIA GPU上で推論し、OpenAI互換APIを提供する。READMEはvLLMによるバッチ処理とllama.cpp/ggmlの一部を利用すると説明している。対応モデル群やGPU別の測定値はリポジトリの速度レポートに掲載されている。性能値は対象チェックポイント、バッチ、ビルドに依存する。

## 目的・背景

- READMEによると、プロジェクトはGPU対応を主に進めており、速度最適化は継続中。kaiPTQはGGUFファイル内にGGUF、YAQA、QTIP、ITQ形式のテンソルを混在させるチェックポイント形式として説明され、互換ランタイムが必要。

## 依存関係

- Linux x86-64の手順ではPython 3.9以降、C++コンパイラ、CUDA 13互換のNVIDIAドライバを要求。インストーラはチェックアウトしたソース向けにPython 3.12の隔離環境を準備する。DGX Sparkの固定ループ実行ではLinux AArch64、CPython 3.12、sm_121およびNVRTC対応CUDA Toolkit、CUDA対応PyTorch、指定コミットのネイティブvLLMを含むPython環境を要求する。

## 実行条件

- Linux x86-64ではREADME記載のインストール後、`kaillm serve kaitchup/LFM3-1.7B-suisui-GGUF:LFM3-1.7B-suisui-Q4_0_XS.gguf`のようにHugging FaceのリポジトリとGGUFファイル名を指定するか、ローカルのGGUFパスを指定する。サーバーの既定値は127.0.0.1:8000、モデル名kaillm、同時系列スロット8、コンテキスト8192トークン。初回起動ではカーネルとCUDAグラフの準備に数分かかる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux x86-64のREADME記載手順: `git clone --branch main https://github.com/the-kaitchup/kaiLLM.git`、`cd kaiLLM`、`bash install.sh`、`~/.local/bin/kaillm doctor`。rolling LinuxでCUDAビルドが`unsupported GNU version`となる場合、READMEは対応するGCC/G++を`NVCC_CCBIN`、`CC`、`CXX`、`CUDAHOSTCXX`に指定する回避策を示す。

## 変更履歴

- 2026-12-04: 初回登録
