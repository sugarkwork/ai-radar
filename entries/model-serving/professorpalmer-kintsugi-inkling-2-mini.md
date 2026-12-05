---
name: "Kintsugi for Inkling 2 Mini"
genre: "model-serving"
url: "https://github.com/professorpalmer/Kintsugi-Inkling-2-Mini"
repo: "professorpalmer/Kintsugi-Inkling-2-Mini"
license: "Apache-2.0"
stars: 4
language: "Python"
created: "2026-11-23"
updated: "2026-11-23"
forks: 0
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 552
archived: false
flags: ["unverified"]
risk_notes: "READMEはRTX 50のWindows版やH200での実行確認をしていないと記載。対応モデルではないGPUも列挙されているため、利用GPUの対応状況を確認すること。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/CaryPalmerr/status/2124743046570954966"]
fetched_at: "2026-11-23T12:34:43.121913+00:00"
---

# Kintsugi for Inkling 2 Mini

> 出典の確認日時: 2026-11-23 12:33 UTC ～ 2026-11-23 12:34 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Inkling 2 Miniの量子化モデルファイルと、推論サーバー、ランチャー、保存チャット機能を含むWindows/Linux向けバンドルを提供する。READMEでは、12 GB以上のNVIDIA GPUでの利用、最大262,144トークンのコンテキスト、コーディングハーネスとの接続方法を説明している。性能・互換性の数値はREADME記載の作者による測定報告で、独立検証ではない。

## 目的・背景

- 作者は、Inkling 2 Miniの専門家重みを2〜3bitのEXL3 trellis形式に量子化し、12 GB級GPUでも長いコンテキストで利用できるようにしたと説明している。元モデル、量子化方式、エンジン等の由来はREADME記載のCREDITS.mdを参照する構成。

## 依存関係

- READMEによると、NVIDIA GPU、対応するNVIDIAドライバー、および同梱の推論エンジンを使用する。Windowsはドライバー580以降、Linuxは570以降が必要。Linuxバンドルはglibc 2.34以降が必要。

## 実行条件

- READMEではRTX 30/40/50デスクトップ、H100/H200を対応対象として記載し、VRAM 12 GB以上を要求している。RTX 50ノートGPU、RTX PRO Blackwell、H200での確認は未実施。B200/GB200、GB10/DGX Spark、A100以前、RTX 20、AMD、Apple Silicon、Intel GPUは非対応または未対応と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsはGitHub Releasesからバンドルを取得・展開し、Hugging Faceからモデルファイルを`models`フォルダーへ配置して、PowerShellで`powershell -ExecutionPolicy Bypass -File start-server.ps1 -Wait`を実行する。Linux x86_64はReleaseのtar.gzを展開し、モデルを`models/`へ置いて`./start-server.sh --wait`を実行する。詳細は各バンドルのREADMEを参照。

## 変更履歴

- 2026-12-05: 初回登録
