---
name: "K3D-jupyter"
genre: "other"
url: "https://github.com/K3D-tools/K3D-jupyter"
repo: "K3D-tools/K3D-jupyter"
license: "MIT"
stars: 1046
language: "Python"
created: "2015-10-16"
updated: "2026-12-28"
forks: 129
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1256568
archived: false
flags: ["unverified"]
risk_notes: "cinematicレンダラーは実験的で、WebGPUが必要。一部オブジェクトは描画対象外で、APIや出力が変わる可能性がある。READMEのショーケースは作者による説明で、独立した動作検証ではない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130558062440366131"]
fetched_at: "2026-12-28T18:32:06.583753+00:00"
---

# K3D-jupyter

## 出来ること

- WebGPU（ブラウザーにない場合はWebGL2）を使った3Dプロットを作成できる。高水準APIでサーフェス、等値面、ボクセル、メッシュ、点群、VTKオブジェクト、ボリュームレンダラー、カラーマップなどを扱う。Jupyter Notebook/JupyterLab、Google Colab、VS Codeノートブックのウィジェットとして使えるほか、単独HTML/JSも作成できる。レンダラーはsimple（標準ラスター化）、advanced（画像ベースライティングとアンビエントオクルージョン）、cinematic（プログレッシブ・パストレーシング）。

## 目的・背景

- matplotlibのように単独で使いやすく、既存ライブラリ（READMEではVTKを例示）とも連携できる3Dプロットパッケージを目指す。

## 依存関係

- GitHubから直接インストールまたは開発インストールする場合はgit、Node.js、npmが必要。READMEは通常のpip/condaインストールにおける追加依存の詳細を列挙していない。

## 実行条件

- Python 3.9以上とWebGPUまたはWebGL2対応ブラウザーが必要。一般の描画はWebGPUを使い、利用できない場合はWebGL2へ自動フォールバックする。cinematicレンダラーだけはWebGPUが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- pipで`pip install k3d`を実行し、ノートブックで`import k3d`してプロットする。READMEによるとGoogle Colabでも追加設定は不要。

## 変更履歴

- 2026-12-28: 初回登録
