---
name: "ZONOS3-Mini"
genre: "tts-audio"
url: "https://github.com/Zyphra/ZONOS3-Mini"
repo: "Zyphra/ZONOS3-Mini"
license: "MIT"
stars: 394
language: "Python"
created: "2026-10-29"
updated: "2026-12-04"
forks: 55
open_issues: 3
commits_30d: 97
commit_cadence: "daily"
commits_90d: 100
size_kb: 45431
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/ai_hakase_/status/2120820657537585500"]
fetched_at: "2026-12-06T17:11:12.313579+00:00"
---

# ZONOS3-Mini

## 出来ること

- READMEによると、HTTPサーバー、ブラウザー内WebGPUビルド、オフラインPython APIを提供するZONOS3-Miniの推論ランタイム。参照音声または登録済み話者の埋め込みを指定して音声を生成するAPIと、音声を段階的に返すストリーミング手順を掲載している。

## 目的・背景

- READMEでは、Zyphraの多言語テキスト音声合成モデルZONOS3-Mini向けの推論ランタイムと説明されている。

## 依存関係

- READMEの前提はuvとPython 3.12。CUDAサーバーにはCUDA 12.8 Toolkit、ggmlサーバーにはstable Rust toolchainが必要。Pythonサーバーはテキスト正規化ライブラリのPyPI wheelを使い、ggmlのビルドはサブモジュールから同ライブラリをビルドする。重みは公開Hugging Faceリポジトリから取得する手順で、READMEはトークン不要としている。

## 実行条件

- READMEの構成例は、Linux x86_64とNVIDIA GPU向けCUDAサーバー（H100でテストと記載）、Apple Silicon Mac向けMLXサーバー、CPU/CUDA/Metal/Vulkan対応のC++/ggmlサーバー、WebGPU対応ブラウザー内サーバー。PythonサーバーはPython 3.12を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、uvと必要な環境を準備し、リポジトリを取得して依存関係をインストールする。Linux/NVIDIAでは`uv sync --locked --all-packages`、Apple Siliconでは`uv sync --locked --package zonos3-mlx`を実行し、対応するサーバースクリプトを起動する。Studioを開くか、`POST /v2/generate`にテキストと参照音声または話者埋め込みIDを渡して生成する。README掲載の手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-06: 初回登録
