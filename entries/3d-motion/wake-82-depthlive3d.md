---
name: "DepthLive3D"
genre: "3d-motion"
url: "https://github.com/wake-82/DepthLive3D"
flags: ["unverified"]
risk_notes: "READMEに記載された機能・速度や画質に関する説明は作者の記述であり、独立した実機検証結果ではありません。"
repo: "wake-82/DepthLive3D"
stars: 9
forks: 0
open_issues: 0
size_kb: 57551
language: "Python"
created: "2026-08-21"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 37
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/awe0_io/status/2136037168724558058"]
fetched_at: "2026-12-24T15:22:40.398358+00:00"
---

# DepthLive3D

## 出来ること

- READMEによると、AIベースの深度マッピングでPC画面をリアルタイムに3D変換でき、2D動画ファイルの変換にも対応します。出力先としてOpenXR、Half SBS、Full SBS、Top-and-Bottom、アナグリフを挙げています。VR、3Dテレビ、ARグラス、3Dモニター向けの各出力についても説明されています。機能説明はREADMEの記載で、個別環境での動作は独立確認していません。

## 目的・背景

- 通常の2D画面や動画に深度を付け、対応する表示機器で立体視する用途のツールです。作者は、Zipdepthは軽量・高速、VDAは処理負荷が高い一方で時間方向の一貫性に優れると説明し、Distill-Any-Depthを中間的な選択肢として紹介しています。これらはREADMEに記載された説明です。

## 依存関係

- README記載の要件は、Windows 10/11 64-bit、CUDA対応NVIDIA GPU、CUDA 12.6または12.8に対応するNVIDIAドライバー、Python 3.12、Git、約10 GBの空き容量です。VR出力にはOpenXR対応ヘッドセットが任意で必要です。GPU世代によりCUDA版が分かれ、インストーラーが自動判定すると説明されています。

## 実行条件

- READMEでは、GTX 10xx系からRTX 40xx系にはCUDA 12.6、RTX 50xx系以降にはCUDA 12.8を案内しています。TensorRTはRTX 2000系以降に対応し、GTX 10系では非対応と記載されています。Dual-Monitor 3D Outputには外部モニターまたは仮想モニターが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、GitHub Releasesからファイルを取得して展開し、Microsoft Visual C++ Redistributable x64をインストールします。torch.compileまたはTensorRTを使う場合は長いパスを有効にして再起動し、FullまたはLiteのインストーラーを実行します。完了後にRun.batを起動し、画面のリアルタイム変換はLive 3D、動画変換はConverted 3Dを選択します。Lite版ではtorch.compileとTensorRTは含まれず、後から個別インストールできるとREADMEに記載されています。

## 変更履歴

- 2026-12-24: 初回登録
