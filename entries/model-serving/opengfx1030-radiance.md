---
name: "Radiance (opengfx1030/radiance)"
genre: "model-serving"
url: "https://github.com/opengfx1030/radiance"
repo: "opengfx1030/radiance"
license: "Apache-2.0"
stars: 21
language: "C++"
created: "2026-12-09"
updated: "2026-12-27"
forks: 10
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 150530
archived: false
flags: ["unverified"]
risk_notes: "投稿が言及する量子化の詳細、KL評価、Stock版との差分は、添付READMEでは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2137051856857678142"]
fetched_at: "2026-12-27T18:05:11.227815+00:00"
---

# Radiance (opengfx1030/radiance)

## 出来ること

- AMD GPU向けの推論サーバー。言語・視覚言語モデル、埋め込み、再ランキング、音声認識、音声合成、音楽・画像・動画・3D生成を単一プロセス・単一ポートで提供するとREADMEに記載されています。HTTP/WebSocket APIはOpenAI、Anthropic、vLLM、llama-server形式を扱うとされています。

## 目的・背景

- READMEはこのリポジトリをAMD RDNA2（gfx1030 / libgfx1030）向けフォークと説明し、上流をStillDeadcode/radianceとして示しています。

## 依存関係

- ソースビルドにはLinux、git、CMake 3.21以降、Ninja、C++20が必要とREADMEに記載されています。ROCm 10.1同梱のclangでテストされ、ROCm 7.2もサポートすると記載されています。

## 実行条件

- README記載のDocker手順では、ROCm 10.1対応のamdgpuカーネルドライバーが必要で、ホストへのROCmインストールは不要です。ソースビルドはLinux向けです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのソースビルド手順は、リポジトリを取得して `./build.sh` を実行します。CPUバックエンドのみなら `./build.sh --no-hip`、特定GPU向けクロスコンパイルなら `cmake -S . -B build -G Ninja -DRAD_GPU_TARGETS='gfx1201'` と記載されています。

## 変更履歴

- 2026-12-27: 初回登録
