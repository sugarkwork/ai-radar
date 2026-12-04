---
name: "MiniMax-H3 ncnn Vulkan"
genre: "video-gen"
url: "https://github.com/nihui/h3-ncnn-vulkan"
repo: "nihui/h3-ncnn-vulkan"
flags: ["unverified"]
risk_notes: "README記載の機能・必要容量・メモリ見積もり・性能値は配布者の説明であり、独立検証はしていない。完全なモデル一式には約206 GB必要と記載されている。"
stars: 40
forks: 6
open_issues: 3
size_kb: 5137
language: "C++"
created: "2026-11-19"
updated: "2026-11-27"
archived: false
license: "Apache-2.0"
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/NFT_Chen/status/2126623220745060815"]
fetched_at: "2026-11-28T15:31:51.471535+00:00"
---

# MiniMax-H3 ncnn Vulkan

## 出来ること

- MiniMax-H3をncnnで実行し、テキスト、最初と最後のフレーム、または画像・動画・音声の参照から動画とステレオ音声を生成する実装。READMEには動的な解像度・フレーム数、中間キーフレーム、LoRA、WebMおよびMatroska出力も記載されている。

## 目的・背景

- MiniMax-H3の動画・音声生成をncnnの推論基盤で実行するプロジェクト。READMEはVulkan GPUアクセラレーション、BF16のテキストエンコーダーとDiT、FP32のvision・VAEを説明している。性能表の値はREADME記載の比較値で、独立実測ではない。

## 依存関係

- 推論にはVulkan対応GPUとドライバーが必要。配布者は、推論時にCUDA、PyTorch、Python、FFmpegへの依存がないと説明している。利用するモデルファイルに応じたディスク容量と、重みをディスク経由でストリーミングする場合は数十GiBの空きがあるディスク領域も必要。

## 実行条件

- Linux x86-64（glibc 2.28以降）、macOS universal（Apple siliconおよびIntel）、Windows x86-64向けZIPをREADMEが案内している。RAM・VRAMの見積もりは解像度、フレーム数、参照、設定に依存し、OSとVulkanドライバー用の追加容量が必要。READMEは、ディスクページング時にプロセスRAMが見積もりを超える場合があるとも記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 配布ZIPを展開し、READMEの例に従ってHugging Face CLIでモデルファイルを`models/`へ取得する。T2VAの既定50点スケジュール用ファイル一式は約128 GBと記載されている。パッケージルートから、例として`h3-ncnn-vulkan -p "A red ceramic teapot slowly rotates on a pale oak table in daylight." -s 384,256 -f 56 -o teapot.webm`を実行する。FL2VAは`-t fl2va`と画像入力、参照入力は`-t ref2va`と各種参照オプションを使う。

## 変更履歴

- 2026-12-04: 初回登録
