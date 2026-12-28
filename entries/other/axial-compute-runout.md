---
name: "runout"
genre: "other"
url: "https://github.com/Axial-Compute/runout"
repo: "Axial-Compute/runout"
license: "Apache-2.0"
stars: 183
language: "Python"
created: "2026-12-03"
updated: "2026-12-08"
forks: 18
open_issues: 1
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 582
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能比較・精度値はリポジトリ作者による記載で、独立検証は未確認。README添付が途中で切れているため、末尾の制約事項は確認できていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130890258267181122"]
fetched_at: "2026-12-28T04:43:44.467805+00:00"
---

# runout

## 出来ること

- PythonパッケージおよびCLIでCAD部品の形状を検査するツール。READMEでは、静的なクリアランス・干渉検査、連続引き抜き経路の検証、剛体姿勢の一括検査、壁厚検査、MuJoCo Warp向け接触コールバックを挙げている。入力形式はSTL・OBJで、STEPは`runout[step]`追加時に読み込めると記載。

## 目的・背景

- CADアセンブリの形状検証をGPU上で行うためのPythonパッケージ。READMEは、離散ステップでは見落とし得る薄い止め輪やシムを連続引き抜き検査で扱うこと、壁厚スキャンで外側の空隙を無視することを説明している。これらの効果とベンチマーク値は作者のREADME記載で、独立検証は未確認。

## 依存関係

- 基盤はNVIDIA Warp。基本インストールは`pip install runout`。READMEには機能別の追加依存として、厳密な重なり体積とSTL出力向け`manifold3d`、STEP読み込み向けOpenCASCADE 8（`nanocct`）、MuJoCo Warp接続向け`mujoco_warp >= 4.0`が記載されている。

## 実行条件

- Python 3.10以上。`runout[mujoco]`はPython 3.11以上、`runout[step]`はPython 3.12で`nanocct` wheelを導入するとREADMEに記載。CUDA GPUのほか、Warp CPUおよびNumPyへのフォールバックがあるとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`pip install runout`後にPythonで`runout.load_part_from_file("housing.stl", device="cuda:0")`のように部品を読み込み、`runout.check_assembly_geometry_gpu(parts, min_clearance_mm=0.03)`で静的検査を行う。CLIでは`runout check assembly/ --min-clearance 0.03 --json`の例がある。

## 変更履歴

- 2026-12-28: 初回登録
