---
name: "tela"
genre: "video-gen"
url: "https://github.com/dragonsn/tela"
flags: ["unverified"]
risk_notes: "添付READMEはPrivate H3LiveChat forkと明記。Quick Installの取得先は sfumato-ai/tela であり、対象forkへの適用は未確認。公開版の性能値、機能、BUSL-1.1の利用条件がこのforkにも適用されるかは不明。 GitHub APIでライセンスを確認できていません。"
repo: "dragonsn/tela"
stars: 1
forks: 0
open_issues: 0
size_kb: 35566
language: "C++"
created: "2026-12-15"
updated: "2026-12-19"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134977201065824482"]
fetched_at: "2026-12-21T12:33:58.418486+00:00"
---

# tela

## 出来ること

- READMEはMiniMax-H3系の動画・音声・静止画推論を扱うC++20/CUDAエンジンを説明する。CLI、OpenAI互換HTTPサーバー、アップスケーリングなどを紹介している。これらの機能のfork固有の実装状況は未確認。

## 目的・背景

- Pythonのノードグラフに依存しない推論実行と、CLIやHTTP経由での利用を目指すとREADMEは説明する。対象はPrivate H3LiveChat forkと記載されている。

## 依存関係

- Windows x64では、NVIDIA CUDA Toolkit 12.xから cublasLt64_12.dll と cudart64_12.dll を別途入手するよう指定されている。

## 実行条件

- READMEのGPU対応表はRTX 30/40/50、RTX PRO 6000、DGX Sparkを挙げ、sm_75とsm_80を非対応としている。fork固有の対応範囲と利用許諾は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのWindows向け手順では、リンクされた tela-v0.5.19-h3livechat-20261219 リリースを参照し、4個のEXEと h3.dll を H3LiveChat/releases/latent-20261214-live/bin/ に配置する。CUDA 12.xのWindows x64版から指定の2個のDLLを別途用意する。バイナリとソースは非公開リポジトリ内に保持するよう指定されている。ビルド・設定の詳細は H3LIVECHAT-FORK.md への参照がある。手順の実用性・再現性は未検証。

## 変更履歴

- 2026-12-22: 初回登録
