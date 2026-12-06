---
name: "tela"
genre: "video-gen"
url: "https://github.com/sfumato-ai/tela"
repo: "sfumato-ai/tela"
license: "unknown"
stars: 631
language: "C++"
created: "2026-11-29"
updated: "2026-12-06"
forks: 66
open_issues: 9
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 27022
archived: false
flags: ["unverified"]
risk_notes: "READMEの速度・VRAM・品質の数値は作者側が示すベンチマーク結果で、独立した再測定はしていない。利用可能なREADME本文がQuickstartの手順部分を含まないため、最短手順の詳細は確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/linlin454136/status/2129085510438236583"]
fetched_at: "2026-12-06T05:33:55.360207+00:00"
---

# tela

## 出来ること

- 公式READMEによると、telaはMiniMax-H3系モデル向けのC++20/CUDA推論エンジンで、動画・音声・静止画の生成を扱う。CLI（`tela render`、`tela serve`、`tela doctor`、`tela quantize`）、永続HTTPサーバー、Agent Skillを備えると説明されている。

## 目的・背景

- READMEは、コードを実行するエージェント向けに、Pythonのノードグラフを介さず操作できる単一バイナリの推論エンジンとして位置づけている。速度や品質に関する数値はREADME記載の作者側ベンチマーク結果。

## 依存関係

- READMEはC++20とCUDAを用いると記載している。その他の依存関係は、確認できたREADME本文からは特定できない。

## 実行条件

- READMEは6 GBから96 GBのVRAMでの動作をうたい、GPUに応じた量子化・カーネルについて説明している。実際の対応GPUや必要なソフトウェア条件の全容は、確認できた本文だけでは特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 確認できたREADME本文にはQuickstartへのリンクがあるが、具体的な導入・実行手順は含まれていないため記載しない。

## 変更履歴

- 2026-12-06: 初回登録
