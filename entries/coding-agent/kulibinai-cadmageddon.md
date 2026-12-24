---
name: "CADMAGEDDON"
genre: "coding-agent"
url: "https://github.com/kulibinai/cadmageddon"
repo: "kulibinai/cadmageddon"
stars: 26
forks: 3
open_issues: 0
size_kb: 12661
language: "Python"
created: "2026-11-18"
updated: "2026-11-19"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 8
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123277862065123593"]
fetched_at: "2026-12-24T16:23:05.819649+00:00"
---

# CADMAGEDDON

## 出来ること

- メッシュを入力として、スケッチ・押し出し・穴・カットなどの操作で構成される編集可能なCADプログラムを生成します。CadQueryが既定のバックエンドで、FreeCADバックエンドはPartDesignのフィーチャーツリーを`.FCStd`として保存します。READMEによると、エージェントは幾何計測ツールの出力とレンダーを見て次の操作や修正を判断します。

## 目的・背景

- 頂点を手作業で動かす代わりに、寸法やフィーチャーを編集できるCAD表現をメッシュから再構成することを目的としています。READMEでは、再構成の完了条件を入力メッシュとの残差がなくなること、またはモデルが残差の改善を断念することと説明しています。

## 依存関係

- 既定のCadQueryバックエンドはconda-forgeのCadQuery/OpenCASCADEを使います。FreeCADバックエンドは別環境で、README記載のFreeCAD 1.1.3をconda-forgeから導入し、セットアップスクリプトを実行します。描画はPyVista/VTKを使います。モデル推論にはOpenAI互換エンドポイントが必要で、READMEではローカルまたはホスト型の利用を案内しています。

## 実行条件

- README記載の対応OSはLinuxまたはmacOS、Pythonは3.11です。GPUはモデルをサーブする場合にのみ必要とされています。FreeCAD用には別のconda環境を作成します。ヘッドレスLinuxでは`PYVISTA_OFF_SCREEN=true`を設定し、VTKにEGL/OSMesaがない場合は`xvfb-run`を使う手順が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既定のCadQuery環境は`conda env create -f environment.yml`で作成し、`conda activate cadmageddon`で有効化します。モデルを用意した後、`python agent_run.py --mesh data/meshes/part.stl --out runs/ --base-url <endpoint> --model <model-name>`の形式で実行します。README記載の入力形式は`.stl`、`.obj`、`.ply`、`.off`です。FreeCADを使う場合は`freecad/environment.yml`から別環境を作り、`python freecad/scripts/setup_freecad_env.py`を実行してから`--backend freecad`を指定します。

## 変更履歴

- 2026-12-24: 初回登録
