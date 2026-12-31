---
name: "ComfyUI-MAGI2-Atomic"
genre: "video-gen"
url: "https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic"
repo: "AtomicBot-ai/ComfyUI-MAGI2-Atomic"
license: "unknown"
stars: 12
language: "Python"
created: "2026-12-29"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 4107
archived: false
flags: ["unverified"]
risk_notes: "README記載の実行時間・VRAM・RAM値は作者による測定で、独立検証ではありません。RTX 5070の測定はLinux CUDA、Q3 W3A8、640×352、16 steps、LoRAなし。完全なQ3ファイル一式と付属モデルに約234GBおよび作業用空き容量が必要です。READMEは非商用のみとし、営利組織による内部評価もSand AIの事前書面許可が必要と記載。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/rS_alonewolf/status/2138475480970138044"]
fetched_at: "2026-12-31T11:50:42.719002+00:00"
---

# ComfyUI-MAGI2-Atomic

## 出来ること

- READMEでは、量子化したMAGI-2 482Bの重みをRAMとNVMeからストリーミングし、単一のNVIDIA GPUでComfyUIから動画生成すると説明。RTX 5070 12GBの作者測定では、Q3 W3A8、640×352、16 steps、LoRAなしで5.2秒・12.5fps・44.1kHzステレオ音声付きのクリップをMP4出力まで11分23秒、ピークGPUメモリ7.80GiB。ホストRAMはグラフ実行中27.12GB、セットアップ中46.63GBと記載。

## 目的・背景

- 482Bモデルの重みをすべてVRAMへ載せず、必要な重みをRAM・NVMeからGPUへ順次転送して、単一GPUでの実行を可能にする実装としてREADMEが紹介。

## 依存関係

- READMEの記載では、ComfyUI、Python 3.12、PyTorch 2.11.0+cu128、CUDA Toolkit 12.8を使用。ソースビルドにはnvcc、cuBLAS、CMake 3.24以降、C++20コンパイラ、OpenSSLおよびnlohmann-jsonの開発ヘッダーが必要。測定グラフはテキストエンコーダー、Qwen tokenizer、TurboVAED、EAR VAEも使用。

## 実行条件

- READMEの測定環境はLinux x86-64、RTX 5070 12GBまたはRTX 5090 32GB、SM 120。同じビルドを両GPUで実行したと記載。RTX 5070のQ3一式は付属モデルを含め約234GBを要し、高速NVMe上の追加作業領域も必要。別GPUではCUDAアーキテクチャ向けのビルドとカーネル互換性確認が必要とREADMEに記載。利用条件はMAGI Model Community Licenseに従い、READMEは非商用のみと説明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIルートで仮想環境を有効にし、README記載の手順に従ってリポジトリを`custom_nodes/ComfyUI-MAGI2-Atomic`へ取得、`requirements.txt`を導入。ソースビルドの場合はUbuntu系パッケージ、CUDA Toolkit 12.8等を用意して`build.sh`を実行する。対応するQ3チェックポイントとREADME記載の付属モデルを所定の`models/`配下へ配置し、ComfyUIを再起動してRTX 5070向けワークフローを読み込む。READMEには配布アーカイブ利用時のSHA256SUMS照合も記載。

## 変更履歴

- 2026-12-31: 初回登録
