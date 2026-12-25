---
name: "REAL Video Enhancer"
genre: "video-gen"
url: "https://github.com/TNTwise/REAL-Video-Enhancer"
flags: ["unverified"]
risk_notes: "READMEではMacOSのFeatures欄が15+、要件表が14+で一致しないため、最低対応版は不明。高速性や画質向上の程度は独立測定されていない。Windows実行ファイルのトロイの木馬検出について、作者はPyInstallerによる誤検知と説明しているが、安全性は未確認。"
repo: "TNTwise/REAL-Video-Enhancer"
stars: 2531
forks: 179
open_issues: 42
size_kb: 121949
language: "Python"
created: "2023-02-09"
updated: "2026-11-17"
archived: false
license: "AGPL-3.0"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/genneelcool/status/2133697723006071072"]
fetched_at: "2026-12-25T04:03:23.049907+00:00"
---

# REAL Video Enhancer

## 出来ること

- 動画のフレーム補間とアップスケーリングをGUIから利用できる。READMEでは24→48 FPS、1920→3840の例を示す。シーン切り替え検出、レンダリング済み最新フレームのプレビューを備えると作者は説明している。RIFE、GMFSS、IFRNetなどの補間モデルと、SPAN系、AnimeSRなどの拡大モデルを掲載している。

## 目的・背景

- Linux向けの元のRife ESRGAN Appを再設計・拡張したアプリ。作者はWindows、Linux、macOSで補間と拡大を利用しやすくすることを目的としている。処理速度や品質はモデル、GPU、設定に依存し、投稿にある品質向上率はREADMEで裏付けられていない。

## 依存関係

- 推論バックエンドはTensorRT、PyTorch、NCNN。READMEはFFmpeg、Qt、PyTorch、NCNNを利用ソフトとして挙げる。TensorRTはNVIDIA RTX、PyTorchはCUDA 12.6またはROCm 6.2対応GPU、NCNNはVulkan 1.3対応GPUを対象としている。推論にはportable PythonとPIPを使用すると説明されている。

## 実行条件

- 要件表の最低条件はx64デュアルコア、Vulkan 1.3対応GPU、NCNNでVRAM 4 GB、RAM 16 GB、空き容量1 GB。推奨はx64クアッドコア、NVIDIA RTX 20系以降、TensorRTでVRAM 8 GB、RAM 32 GB、空き容量16 GB。Windows 10/11 64bit、Ubuntu 22.04以降などを記載。macOSの最低版はREADME内で不一致。TensorRTは入力解像度ごとの初回最適化に時間がかかり、VRAM不足で失敗する場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの安定版取得手順は `git clone --recurse-submodules https://github.com/TNTwise/REAL-Video-Enhancer --branch 2.4.1`。開発版は `git clone --recurse-submodules https://github.com/TNTwise/REAL-Video-Enhancer`。ビルドはPython 3.10、3.11、3.12を対象に、`python3 build.py --build BUILD_OPTION --copy_backend` と記載されている。BUILD_OPTIONの具体値とGUI操作の詳細は添付READMEでは確認できない。

## 変更履歴

- 2026-12-25: 初回登録
