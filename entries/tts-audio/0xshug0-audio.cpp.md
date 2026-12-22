---
name: "audio.cpp"
genre: "tts-audio"
url: "https://github.com/0xShug0/audio.cpp"
repo: "0xShug0/audio.cpp"
license: "unknown"
stars: 4941
language: "C++"
created: "2026-06-23"
updated: "2026-12-21"
forks: 655
open_issues: 23
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 164707
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは取得情報では不明。モデルごとの利用条件とバックエンド対応範囲は未確認。投稿のv0.9.5とREADMEの記載版が異なるため、最新READMEの仕様をv0.9.5に適用しない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xShug0/status/2122042136203813354"]
fetched_at: "2026-12-21T12:30:03.953068+00:00"
---

# audio.cpp

## 出来ること

- READMEによると、共通CLI・サーバーAPIで音声合成、文字起こし、音楽生成、音声クローニング、声質変換、音源分離を扱う。WebUIには音声生成・比較・字幕編集機能がある。

## 目的・背景

- ggml上のC++音声推論基盤。モデルごとの実行環境を共通化する設計。性能改善は作者の報告であり、対象モデルとハードウェアに依存する。

## 依存関係

- 推論基盤はggml。READMEはネイティブランタイムを説明している。ビルド依存パッケージの詳細は添付範囲では不明。

## 実行条件

- READMEはWindows、Linux、macOSとCPU、CUDA、HIP/ROCm、Vulkan、Metal、WebGPU、SYCLを挙げる。利用可能なバックエンドはモデル・ハードウェアによって異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CPU最適化を利用する場合、READMEは推論時に `--backend cpu --backend-impl optimized_v1` を指定するよう説明している。完全なビルド・モデル取得コマンドは添付範囲にない。

## 変更履歴

- 2026-12-22: 初回登録
