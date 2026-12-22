---
name: "Atta"
genre: "3d-motion"
url: "https://github.com/laszapens/Atta"
repo: "laszapens/Atta"
stars: 72
forks: 4
open_issues: 1
size_kb: 4498
language: "Python"
created: "2026-11-03"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 45
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2134120519880658949"]
fetched_at: "2026-12-22T14:43:50.700786+00:00"
---

# Atta

## 出来ること

- JSON Spec v3から形状を生成し、寸法・体積・トポロジーなどを測定できます。検証結果はpass・degraded・failの3段階で、出力時に検証を適用します。GLB、3MF、STL、OBJなどに出力できます。STEPとDXFには追加依存関係が必要です。Blenderは標準機能には不要で、.blend出力やスタジオレンダリングなどに使用します。

## 目的・背景

- 作者はLLMから利用できる3Dモデリング・CADカーネルとして設計しています。モデルの再構築に使う仕様を保持し、MCPでは生成・検査・出力・モジュール管理の4ツールを標準公開しています。

## 依存関係

- Python 3.10以上。コア依存はnumpy、scipy、trimesh、manifold3d、pillow。STEP用のbrep追加構成はbuild123d / OpenCASCADE、DXF用のdrawing追加構成はezdxfを使用します。

## 実行条件

- READMEの手順はUnix系シェルの仮想環境を使用します。仕様の単位はmm・deg、上方向は+Zです。Windows固有の手順は添付READMEの範囲では不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに沿ってインストールし、サンプルを生成・検査・出力します。
```bash
git clone https://github.com/laszapens/Atta.git atta && cd atta
python3 -m venv .venv && . .venv/bin/activate
pip install -e .
python3 -m atta doctor --deep
python3 -m atta model --spec-file examples/bracket/spec.json
python3 -m atta inspect --wall --preview --preview-modes quad,zebra,curvature
python3 -m atta deliver --formats glb,3mf,stl,obj
```
STEPやDXFを使う場合は、それぞれ `pip install -e ".[brep]"`、`pip install -e ".[drawing]"` を追加します。

## 変更履歴

- 2026-12-22: 初回登録
