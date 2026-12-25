---
name: "warpgrid"
genre: "model-serving"
url: "https://github.com/cglab-public/warpgrid"
flags: ["unverified"]
risk_notes: "unverified。性能値はREADMEの作者報告であり、独立した再現性は未確認。ライセンスは取得情報から確定できない。具体的なビルド手順とOSバージョン要件は提供されたREADME範囲では確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "cglab-public/warpgrid"
stars: 125
forks: 22
open_issues: 22
size_kb: 16357
language: "C++"
created: "2026-11-24"
updated: "2026-12-25"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2136228934588994000"]
fetched_at: "2026-12-25T02:50:07.023054+00:00"
---

# warpgrid

## 出来ること

- READMEによると、CUDA、ROCm/HIP、Apple Metal 4の各バックエンドを持つLLM推論エンジン。EXL3の1.5～8.0 bpw対応、DFlash2、MoE、HTTP/SSE、SSDキャッシュを説明している。対応モデルとGPUの組み合わせは版ごとに異なる。

## 目的・背景

- 統合メモリ搭載ワークステーションやローカルGPU向けに、GPUメモリ階層を考慮した推論処理を提供する。READMEにはDGX Spark、AMD Strix Halo、Apple M5 Maxでの作者による測定例がある。

## 依存関係

- READMEはC++20の共通実装とCUDA、ROCm/HIP、Metal 4のバックエンドを記載している。完全なビルド依存パッケージ一覧は提供範囲では確認できない。

## 実行条件

- README記載のCUDA対象はsm_86、sm_89、sm_120a、sm_121a。AMDはgfx950とgfx1151、AppleはApple Silicon Metal 4。モデル形式や並列構成に応じて条件が変わる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Releasesで対象版の配布物を確認し、READMEが参照するRECIPES.mdでモデルとGPUに合う起動例を確認する。READMEにはDFlash2の設定例として`--dflash2 --draft-k 3`、無効化の説明として`DRAFT_K=0`が掲載されている。完全な起動コマンドは提供範囲では確認できない。

## 変更履歴

- 2026-12-25: 初回登録
