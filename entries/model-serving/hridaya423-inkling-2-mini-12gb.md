---
name: "Inkling 2 Mini 12GB（inkling-fast / mixB）"
genre: "model-serving"
url: "https://github.com/hridaya423/inkling-2-mini-12gb"
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは確認できず、利用条件は不明。速度・品質の数値はREADME記載の作者報告で、独立検証は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "hridaya423/inkling-2-mini-12gb"
stars: 1
forks: 0
open_issues: 0
size_kb: 8
language: "unknown"
created: "2026-11-22"
updated: "2026-11-22"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2124642085621907793"]
fetched_at: "2026-12-27T07:02:24.705224+00:00"
---

# Inkling 2 Mini 12GB（inkling-fast / mixB）

## 出来ること

- READMEでは、Inkling 2 MiniのmixB GGUFをinkling-fast版llama.cppで実行し、チャット、ツール呼び出し、画像入力、プロンプトキャッシュを有効にしたOpenAI互換サーバーを起動する手順を案内している。速度・VRAM使用量・品質の数値はREADMEに記載された作者の測定報告である。

## 目的・背景

- READMEによると、通常のllama.cppではmixBのexpert down-projection tensorが1152列から1280列へゼロパディングされている形式を読み込めないため、inkling-fastビルドを使う。READMEは、量子化、attentionメモリ、kernel launch overheadへの対処を技術背景として説明している。

## 依存関係

- inkling-fast版llama.cppとmixB GGUFを使用する。画像入力を使う起動例ではmmproj-Inkling-2-Mini-BF16.ggufも指定する。Linux等でソースからビルドする例は、CUDAを有効にしたCMakeビルド。

## 実行条件

- README記載の要件はNVIDIA GPU、VRAM 12GB、空き容量約12GB。Windows向け案内はRTX 40シリーズ／sm_89の事前ビルド版で、測定環境はRTX 4070 Ti 12GB、i9-13900K、Windows、CUDA 12.4。Linuxまたは他のNVIDIA GPU向けにはソースビルド手順を掲載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. WindowsではREADME記載のinkling-fastリリースからzipを2つ取得して同じフォルダに展開する。Linux等では `git clone -b inkling-fast https://github.com/hridaya423/llama.cpp` の後、`cmake -B build -DGGML_CUDA=ON -DCMAKE_BUILD_TYPE=Release` と `cmake --build build --config Release -j` を実行する。2. `hf download hridya423/Inkling-2-Mini-12GB-GGUF --local-dir Inkling-2-Mini-12GB` でモデルを取得する。3. README掲載の `llama-server` コマンドでGGUFとmmprojを指定し、`-c 65536`、`-ctk q8_0 -ctv q8_0`、`--no-mmproj-offload` 等を設定して起動する。READMEはVRAM使用量を変更した後に `nvidia-smi` で確認するよう案内している。

## 変更履歴

- 2026-12-27: 初回登録
