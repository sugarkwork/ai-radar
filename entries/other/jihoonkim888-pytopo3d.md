---
name: "PyTopo3D"
genre: "other"
url: "https://github.com/jihoonkim888/PyTopo3D"
repo: "jihoonkim888/PyTopo3D"
stars: 94
forks: 17
open_issues: 2
size_kb: 27098
language: "Python"
created: "2025-03-13"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 49
commits_90d: 49
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2133992110269603889"]
fetched_at: "2026-12-23T09:22:24.599535+00:00"
---

# PyTopo3D

## 出来ること

- 箱、STLメッシュ、STEPソリッドを起点に、荷重・支持・空隙を指定してSIMP法で材料配置を最適化する。密度をNumPy配列またはSTLとして出力できると公式READMEは説明している。

## 目的・背景

- 研究・教育向けに、材料量の制約下でコンプライアンスを最小化する。支持部の材料保持には preserve、空隙の確保には exclude を使う。

## 依存関係

- Pythonパッケージ pytopo3d を使用する。CLIとサンプルスクリプトはリポジトリのルートで python -m pip install . を実行する。投稿にあるCuPyの依存条件は添付READMEでは確認できない。

## 実行条件

- READMEはCPUまたはNVIDIA GPUでの計算を案内している。GPU固有のインストール条件やOS対応範囲は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 新しい作業ディレクトリで python -m pip install pytopo3d==0.6.0 を実行する。
2. import pytopo3d as topo とし、rho, info = topo.top3d(nelx=12, nely=4, nelz=6, volfrac=0.4, penal=3, rmin=1.5, disp_thres=0.5, return_info=True) を実行する。
3. info['stop_reason'] が 'converged' の場合、topo.voxel_to_stl(rho, level=0.5).export('beam.stl') で保存する。READMEによる密度配列の形状は (4, 12, 6)。

## 変更履歴

- 2026-12-23: 初回登録
