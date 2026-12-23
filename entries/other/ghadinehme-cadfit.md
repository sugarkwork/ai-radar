---
name: "CADFit"
genre: "other"
url: "https://github.com/ghadinehme/CADFit"
license: "unknown"
repo: "ghadinehme/CADFit"
stars: 122
forks: 17
open_issues: 1
size_kb: 2659
language: "Python"
created: "2026-04-29"
updated: "2026-12-04"
archived: false
commits_30d: 1
commits_90d: 2
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2135580306006761565"]
fetched_at: "2026-12-23T18:30:57.108739+00:00"
---

# CADFit

## 出来ること

- 公式READMEは、watertight meshから幾何フィードバックを使って編集可能なCAD構築手順を復元する最適化フレームワークと説明している。Extrude、Revolve、Fillet、Chamfer、Union、Cutを挙げ、STL、point cloud、画像から生成されたmeshを扱うとしている。これらはREADMEでの説明であり、ここでは独立に実行確認していない。

## 目的・背景

- 単一の予測でCADプログラムを生成する方式ではなく、実行可能なCADプログラムをIoU駆動で最適化し、段階的に形状へ適合させる手法としてREADMEに記載されている。

## 依存関係

- READMEは依存関係の導入に `pip install -r requirements.txt` を案内しているが、依存パッケージの一覧は添付README本文にない。

## 実行条件

- READMEのQuick StartではPython 3.10のconda環境を作成する。対応OS、ハードウェア要件、実用時の性能条件はREADMEに明記されていない。READMEはCC BY-NC 4.0を掲げ、学術・研究用途向けと説明し、商用ライセンスの問い合わせ先を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `conda create -n cadfit-env python=3.10 && conda activate cadfit-env`、続けて `pip install -r requirements.txt`。フォルダ内のSTLを処理するには `python run_pipeline.py <input_folder>` を実行する。出力先は `<input>_runs/<stl_id>/` とされ、`--output-folder OUT` で変更できる。実行・再現性は未確認。

## 変更履歴

- 2026-12-23: 初回登録
